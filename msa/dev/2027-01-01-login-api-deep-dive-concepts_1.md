# 로그인 API 구현에서 파생된 개념 정리 (Deep Dive)

로그인 API를 만들며 마주친 개념들을 "왜 그렇게 동작하는가" 수준까지 정리.

## 1. JWT의 구조와 "클레임"이라는 단어

- JWT = `헤더.페이로드.서명` 세 덩어리를 점으로 이은 문자열. 페이로드는 **클레임(claim)들의 모음**이다.
- 클레임은 key-value 항목 하나하나(`sub`, `role`, `exp`...). RFC 7519는 클레임을 "주체에 대해 **주장되는** 정보"로 정의한다 — 토큰 내용은 사실이 아니라 **발급자의 주장**이고, 서명이 검증되어야 비로소 "우리 서버가 한 주장이며 변조되지 않았다"가 보장된다. 서명 확인 전의 클레임은 그냥 남의 말이다.
- 클레임 3부류: 표준이 예약한 등록 클레임(sub/iat/exp — 빌더에 전용 메서드가 있는 이유), 공개 클레임, 발급자·검증자끼리 약속한 비공개 클레임(우리 `role`).
- **서명은 암호화가 아니다.** 변조는 막지만 페이로드는 Base64라 누구나 읽는다 → 클레임에 비밀번호·개인정보 금지.
- 구현 디테일: `Instant.now()`를 변수로 한 번만 캡처해 iat·exp에 같은 시각 사용. `Keys.hmacShaKeyFor`는 256비트 미만 키를 WeakKeyException으로 거부(fail-fast). 문자열→바이트 변환은 항상 `StandardCharsets.UTF_8` 명시(OS 기본 인코딩 차이로 환경마다 다른 키가 나오는 것 방지).

## 2. 스프링 설정의 계층: Environment와 프로퍼티 소스

`${JWT_SECRET}`은 "다른 yml을 본다"가 아니라, 기동 시 여러 출처를 쌓아 만든 **Environment**(하나의 속성 저장소)에서 찾는다. 우선순위(위가 이김):

1. 커맨드라인 인자 (`--jwt.secret=...`)
2. OS 환경변수 (`JWT_SECRET` — relaxed binding으로 `jwt.secret`과 매칭)
3. 자바 시스템 프로퍼티 (`-D`)
4. `application-{프로필}.yml`
5. `application.yml`

- 4~5번은 jar 안에 포장되는 "코드 레벨", 1~3번은 jar 바깥 "실행 환경 레벨". **바깥이 안을 이기는 설계 덕에 한 번 빌드한 jar를 환경마다 재빌드 없이 배포**할 수 있다.
- application-local.yml이 동작한 원리는 placeholder 해석이 아니라 **덮어쓰기**: 4번 층이 `jwt.secret`이라는 속성 자체를 정의하면 5번 층의 `${JWT_SECRET}`짜리 값은 밀려난다.
- 겪은 함정 1: 커스텀 설정(`jwt:`)을 `spring:` 아래에 넣으면 `spring.jwt.secret`이 되어 `prefix = "jwt"` 바인딩에 안 잡힌다. 커스텀 네임스페이스는 최상위에.
- 겪은 함정 2: 프로필이 비활성이라 placeholder가 미해석되면 에러가 아니라 **문자열 `${JWT_SECRET}` 그대로**(13바이트)가 값으로 들어갈 수 있다. 104비트 WeakKeyException의 정체가 이것이었다.
- `@ConfigurationProperties` record는 선언일 뿐, `@ConfigurationPropertiesScan`(또는 @EnableConfigurationProperties)이 빈으로 등록해야 바인딩된다. 설정은 "기동 후 불변"이 안전하므로 record의 불변성이 정석. Boot는 `30m`/`14d`를 Duration으로 자동 변환.

## 3. 레이스 컨디션(race condition)

"동시에 실행된 경우"가 아니라 **실행 순서에 따라 결과가 달라지는 상황**. 본질은 "검사"와 "변경" 사이의 틈:

```
A: existsByEmail → false
B: existsByEmail → false   ← A가 INSERT하기 전에 끼어듦
A: INSERT 성공
B: INSERT → 검사는 통과했지만 실제론 중복
```

코드에 버그가 없어도 타이밍만으로 발생하므로 if 검사로는 원천 차단 불가. DB의 UNIQUE 제약은 INSERT 시점에 원자적으로 확인·거부하므로 최후 방어선이 된다. 같은 구조: 재고 차감의 `CHECK (stock >= 0)`, 버튼 연타 중복 주문.

## 4. 해시 두 가지: BCrypt vs SHA-256

| | BCrypt (비밀번호) | SHA-256 (refresh token) |
|---|---|---|
| 속도 | 일부러 느림 | 빠름 |
| salt | 있음 → 같은 입력도 매번 다른 해시 | 없음 → 결정적 |
| 값으로 조회 | 불가능 | 가능 (findByTokenHash) |
| 적합한 입력 | 저엔트로피 (사람이 만든 비밀번호) | 고엔트로피 (랜덤 32바이트) |

비밀번호는 후보가 적어 대입 공격이 현실적이므로 느린 해시 + salt가 필수. 랜덤 토큰은 2^256 공간이라 대입이 불가능하므로 조회 가능한 결정적 해시가 맞다. 용도가 해시를 고른다.

부속 지식: `MessageDigest.getInstance("SHA-256")`은 JCA의 팩토리 방식(구현 교체 가능), SHA-256은 모든 JVM 필수 탑재라 NoSuchAlgorithmException은 도달 불가 → IllegalStateException으로 감싸 전파를 끊는 관용구. SecureRandom은 OS 엔트로피 기반 암호학적 난수(Random은 예측 가능해 보안 용도 금지). Base64 URL-safe 변형(`-`/`_`) + withoutPadding으로 어디에 실어도 안전한 문자열.

## 5. @Transactional 롤백 규칙과 noRollbackFor

- 기본 규칙: RuntimeException(과 Error)이 메서드를 빠져나가면 전체 롤백, 체크 예외는 롤백 안 함.
- 함정: "실패를 기록하고 예외를 던진다"는 흐름에서 기록까지 롤백된다. `noRollbackFor = BusinessException.class`로 "예외는 던지되 커밋은 유지".
- 변경 감지(dirty checking): @Transactional 안에서 조회한 엔티티의 필드를 도메인 메서드로 바꾸면 커밋 시점에 UPDATE가 자동으로 나간다. save() 호출 불필요.

## 6. 시각 기반 상태 판정 패턴

시간이 지나면 저절로 변하는 상태는 boolean이 아니라 **기준 시각**으로 저장한다. "풀린다/만료된다"는 사건이 일어나는 게 아니라, 판정(`now < locked_until`)이 더 이상 성립하지 않게 되는 것. 해제 스케줄러가 필요 없고, 해제 로직 누락으로 인한 영구 잠금도 없다. 적용: locked_until, expires_at, 쿠폰·세일 기간.

## 7. JPA Auditing — @CreatedDate는 누가, 언제 채우나

`Column 'created_at' cannot be null` 에러로 배운 것. `@CreatedDate`는 값을 채우는 코드가 아니라 **마커(표시)**일 뿐이고, 실제 동작은 세 부품의 합작이다:

1. `@EnableJpaAuditing` — 감사 기능의 전원 스위치 (설정 클래스에 한 번)
2. `@EntityListeners(AuditingEntityListener.class)` — "이 엔티티가 저장되기 직전에 리스너를 호출해라"는 **엔티티별 연결**
3. `@CreatedDate` — 호출된 리스너가 어느 필드에 채울지 찾는 마커

흐름: `save()` → 커밋 시점 INSERT 직전의 JPA 콜백(@PrePersist)으로 리스너 호출 → 마커 붙은 필드에 현재 시각 주입 → INSERT. **2번이 빠지면 아무도 호출되지 않아** 필드가 null인 채 내려가고, DB의 NOT NULL이 거부한다.

- BaseEntity를 상속하는 엔티티(User 등)는 2번을 상속으로 물려받아 동작한다. BaseEntity를 상속하지 않는 엔티티(RefreshToken — 테이블에 updated_at이 없어 상속하면 `ddl-auto: validate`가 기동을 거부)는 **직접** 리스너를 붙여야 한다.
- 값이 채워지는 시점은 "객체 생성(new/builder)"이 아니라 **영속화 직전**이다. 그래서 save() 전 객체의 createdAt이 null인 건 정상이고, Mockito 단위 테스트에서 captor로 잡은 객체도 null이다 — 리스너는 진짜 JPA 저장 경로에서만 돈다.

## 8. 자바 문법 조각들

- **Optional과 orElseThrow**: Spring Data는 메서드 이름으로 쿼리를 만들고 리턴 타입은 선언한 대로 감싼다. `User`로 선언하면 null(체크 누락 시 한참 뒤 NPE), `Optional<User>`면 "없을 수 있음"이 타입에 박혀 empty 처리를 강제한다. 인자 없는 `orElseThrow()`는 NoSuchElementException(→500), 람다를 주면 우리 에러 체계(BusinessException→401)로 변환.
- **메서드 참조 `::`**: 람다가 "받은 인자로 메서드 하나를 호출만" 할 때의 축약. `RefreshToken::revoke` ≡ `t -> t.revoke()` (인자가 수신자가 되는 클래스::인스턴스메서드형). 인자를 가공하는 순간 람다로 돌아가야 한다. 4가지 모양: 클래스::인스턴스, 클래스::정적, 객체::인스턴스, 클래스::new.
- **record 생성자 바인딩**: 설정·DTO처럼 "만들어진 뒤 변하지 않는 데이터 묶음"에 record가 정석. JwtProperties가 토큰마다 변한다고 오해하기 쉬운데, 담기는 건 토큰이 아니라 토큰을 만드는 고정 재료(키·유효기간)다.
