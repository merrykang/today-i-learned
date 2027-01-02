# 로그인 API 구현하면서 알게된 개념들

## 1. 클레임의 의미

- JWT = `헤더.페이로드.서명` 이은 문자열. 페이로드는 클레임(claim)들의 집합
- 클레임은 key-value 항목 하나하나를 말함(`sub`, `role`, `exp`...). RFC 7519는 클레임을 "주체에 대해 **주장되는** 정보"로 정의
- 토큰 내용은 사실이 아니라 **발급자의 주장**이고 서명이 검증되어야 비로소 변조되지 않은 사실이 보장됨
- 종류: 표준이 예약한 등록 클레임(sub/iat/exp — 빌더에 전용 메서드가 있는 이유), 공개 클레임, 발급자·검증자끼리 약속한 비공개 클레임(커머스 플젝에서 `role`에 해당).
- **서명은 암호화가 아니다.** 따라서 변조는 막지만 페이로드는 Base64라 누구나 읽는다 → 클레임에 비밀번호·개인정보 금지.
- `Instant.now()`를 변수로 한 번만 캡처해 iat·exp에 같은 시각 사용. `Keys.hmacShaKeyFor`는 256비트 미만 키를 WeakKeyException으로 거부.

## 2. 스프링 설정의 계층: Environment와 프로퍼티 소스

`${JWT_SECRET}`은 "다른 yml을 본다"가 아니라, 기동 시 여러 출처를 쌓아 만든 **Environment**(하나의 속성 저장소)에서 찾는다. 우선순위(위가 이김):

1. 커맨드라인 인자 (`--jwt.secret=...`)
2. OS 환경변수 (`JWT_SECRET` — relaxed binding으로 `jwt.secret`과 매칭)
3. 자바 시스템 프로퍼티 (`-D`)
4. `application-{프로필}.yml`
5. `application.yml`

- 4~5번은 jar 안에 포장되는 "코드 레벨", 1~3번은 jar 바깥 "실행 환경 레벨". **바깥이 안을 이기는 설계 덕에 한 번 빌드한 jar를 환경마다 재빌드 없이 배포**할 수 있다.
- application-local.yml이 동작한 원리는 placeholder 해석이 아니라 **덮어쓰기**: 4번 층이 `jwt.secret`이라는 속성 자체를 정의하면 5번 층의 `${JWT_SECRET}`짜리 값은 밀려난다.
- 이 때 local 프로필을 활성시켜줘야함. 그렇지 않으면 WeakKeyException 발생
- `@ConfigurationProperties` record는 선언일 뿐, `@ConfigurationPropertiesScan`(또는 @EnableConfigurationProperties)이 빈으로 등록해야 바인딩된다. 설정은 "기동 후 불변"이 안전하므로 record의 불변성이 정석. Boot는 `30m`/`14d`를 Duration으로 자동 변환.

## 3. race condition

- 레이스의 의미: "동시에 실행된 경우"가 아니라 **실행 순서에 따라 결과가 달라지는 상황**. 본질은 "검사"와 "변경" 사이의 틈:

```
A: existsByEmail → false
B: existsByEmail → false   ← A가 INSERT하기 전에 끼어듦
A: INSERT 성공
B: INSERT → 검사는 통과했지만 실제론 중복
```

- 코드에 버그가 없어도 타이밍만으로 발생하므로 if 검사로는 원천 차단 불가. 
- DB의 UNIQUE 제약은 INSERT 시점에 원자적으로 확인·거부하므로 최후 방어선이 된다. 
- 동일 예시: 재고 차감의 `CHECK (stock >= 0)`, 버튼 연타 중복 주문.

## 4. @CreatedDate는 누가, 언제 채우는지

- `Column 'created_at' cannot be null` 에러로 배운 것. 
- `@CreatedDate`는 값을 채우는 코드가 아니라 **마커(표시)**일 뿐이고, 실제 동작은 세 부품의 합작이다:

1. `@EnableJpaAuditing` — 감사 기능의 전원 스위치 (설정 클래스에 한 번)
2. `@EntityListeners(AuditingEntityListener.class)` — "이 엔티티가 저장되기 직전에 리스너를 호출해라"는 **엔티티별 연결**
3. `@CreatedDate` — 호출된 리스너가 어느 필드에 채울지 찾는 마커

흐름: `save()` → 커밋 시점 INSERT 직전의 JPA 콜백(@PrePersist)으로 리스너 호출 → 마커 붙은 필드에 현재 시각 주입 → INSERT. **2번이 빠지면 아무도 호출되지 않아** 필드가 null인 채 내려가고, DB의 NOT NULL이 거부한다.

- BaseEntity를 상속하는 엔티티(User 등)는 2번을 상속으로 물려받아 동작한다. BaseEntity를 상속하지 않는 엔티티 RefreshToken은 **직접** 리스너를 붙여야 한다.
- 값이 채워지는 시점:  "객체 생성(new/builder)"이 아니라 **영속화 직전**이다. 그래서 save() 전 객체의 createdAt이 null인 건 정상이고, Mockito 단위 테스트에서 captor로 잡은 객체도 null이다

## 5. 자바 깨알 문법

- **메서드 참조 `::`**: 람다가 "받은 인자로 메서드 하나를 호출만" 할 때의 축약. `RefreshToken::revoke` ≡ `t -> t.revoke()` 
  - 4가지 종류: 클래스::인스턴스, 클래스::정적, 객체::인스턴스, 클래스::new.
- **record 생성자 바인딩**: 설정·DTO처럼 "만들어진 뒤 변하지 않는 데이터 묶음"에 사용
  - JwtProperties가 토큰마다 변해서 record를 사용하지 않는다고 생각할 수 있음. but 담기는 건 토큰이 아니라 토큰을 만드는 키, 유효기간이므로 바뀌지 않아서 record 사용 가능
