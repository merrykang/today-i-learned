# 로그인 API 기술적 결정 사항

## 1. Access Token = JWT, Refresh Token = 불투명 랜덤 문자열

두 토큰의 역할이 달라서 형태도 다르게 했다.

| | Access Token | Refresh Token |
|---|---|---|
| 형태 | JWT (HS256, jjwt 0.13.0) | SecureRandom 32바이트 → Base64URL 43자 |
| 검증 | 서명 + exp만 확인, **DB 안 감** | **DB에 검증 데이터 저장함** |
| 수명 | 30분 | 14일 |
| 강제 만료 | 불가능 (stateless 이기 때문)| 가능 (revoked_at) |

- JWT는 필요한 정보(sub=userId, role)를 토큰이 직접 들고 다녀서 매 요청 DB 조회가 없다. 대신 발급 후엔 서버가 회수할 수 없다.
- 그 회수 불가능을 보완하는 게 DB 관리형 refresh token이다. 빠른 검증(access)과 강제 만료 능력(refresh)을 토큰 두 개에 나눠 담았다.
- Refresh는 어차피 DB에서 조회하므로 서명(JWT)이 필요 없다 → SecureRandom 값이면 충분.

## 2. Refresh Token은 SHA-256 해시만 저장

```java
refreshTokenRepository.save(RefreshToken.builder()
        .tokenHash(sha256(rawToken))   // 원문은 클라이언트만 갖는다
        ...
```

- 만에 하나 DB가 유출되더라도 해시에서 원문을 역산할 수 없으므로 저장된 값으로는 인증이 불가능하다.
- **BCrypt가 아니라 SHA-256 사용한 이유**: BCrypt는 salt 때문에 같은 입력도 매번 다른 해시가 나와 `findByTokenHash` 조회가 불가능하다. 비밀번호(사람이 만든 저엔트로피 값)는 느린 해시로 보호해야 하지만, 2^256 경우의 수인 랜덤 토큰은 추측이 불가능하므로 빠른 해시로 보호 가능

## 3. Refresh Token Rotation

- 재발급(reissue) 시 사용한 토큰은 `revoke()`하고 새 토큰을 발급한다. 
- 토큰 하나가 노출되더라도 유효한 시간 창을 좁히고, 폐기된 토큰으로 들어오는 요청(정상 흐름에선 없어야 함)을 이상 징후로 탐지할 수 있다. 
- 폐기는 DELETE가 아니라 `revoked_at` 시각 기록(soft delete) 으로 처리함. 폐기 시점 추적과 이상 탐지가 가능하기 때문

## 4. 계정 잠금: boolean이 아니라 시각(locked_until)으로 처리한 이유

```java
public boolean isLocked() {
    return lockedUntil != null && LocalDateTime.now().isBefore(lockedUntil);
}
```

- `is_locked` boolean으로 설계하면 10분 뒤 풀어줄 스케줄러나 해제 코드가 필요하고, 그게 빠지면 영구 잠금 계정이 생긴다. -> 비효율적
- BUT 해제 예정 시각을 저장하고 판정 시점에 비교하면 **아무 UPDATE 없이 저절로 풀린다**. refresh token의 expires_at, 쿠폰 유효기간도 같은 패턴
- 결론:  **"시간이 지나면 변하는 상태는 boolean이 아니라 기준 시각으로 저장한다"**.

## 5. 실패 카운트와 트랜잭션 롤백의 충돌되는 경우 처리 방법

```java
@Transactional(noRollbackFor = BusinessException.class)
public AuthLoginResponse login(...) {
```

비밀번호가 틀리면 failed_login_count를 올리고 예외(401)를 던지는데, `@Transactional`은 RuntimeException에 전체 롤백이 기본이라 **카운트 증가까지 되돌아가 잠금이 영원히 안 걸리는** 함정이 있다. `noRollbackFor`로 "예외는 던지되 커밋은 유지"를 만들었다.

## 6. 로그인 실패 사유가 이메일 때문인지, 비번 때문인지 구분하지 않고 401 하나로 응답하는 이유

- 구분해서 알려주면 로그인 폼이 특정 이메일의 가입 여부를 확인해주게 됨. 
- 이는 보안 상 취약: 실존 계정만 노린 공격과 그 서비스를 사칭한 맞춤 피싱 당할 수 있음
- BUT 회원가입 시 409 DUPLICATE_EMAIL: 이 에러도 같은 맥락에서 보안상 취약할 수 있음. 대규모 서비스라면 이메일 인증 방식으로 가려야 맞지만 일단은 이 에러를 그대로 반환하기로 결정. 추후의 todo 대상으로 지정

## 7. 시크릿 주입 설계와 WeakKeyException이 잡아준 사고

`jwt.secret: ${JWT_SECRET}` 자리표시자는 특정 파일을 보는 게 아니라, 스프링이 기동 때 여러 출처를 쌓아 만든 Environment에서 값을 찾는다. 읽는 순서(위가 이김):

1. 커맨드라인 인자 (`--jwt.secret=...`)
2. OS 환경변수 (`JWT_SECRET` — relaxed binding으로 `jwt.secret`과 매칭)
3. 자바 시스템 프로퍼티 (`-Djwt.secret=...`)
4. `application-local.yml` (local 프로필 활성 시)
5. `application.yml` (`${JWT_SECRET}` 자리표시자가 적힌 곳)

- 운영 설계: 로컬은 4번(gitignore된 application-local.yml)에 실제 값을 두고, 운영은 2번(k8s Secret → 환경변수)으로 주입. 바깥(1~3)이 안(4~5)을 이기는 덕에 **같은 jar를 재빌드 없이 환경마다 다른 값으로** 돌릴 수 있다.
- 사고: local 프로필 없이 기동하자 1~4 어디에도 값이 없었고, 미해석 자리표시자 문자열 **`${JWT_SECRET}` 그 자체(정확히 13바이트 = 104비트)**가 키로 쓰였다. jjwt가 RFC 7518의 최소 키 길이(256비트) 미달로 WeakKeyException을 던져 **기동 자체가 거부**됐다.
- 교훈: "시크릿이 없으면 뜨지 않는다"는 fail-fast가 의도대로 동작해, 약한 키로 조용히 돌아가는 사고가 배포 전에 잡혔다. 미해석 플레이스홀더는 에러가 아니라 문자열 그대로 들어올 수 있다는 것도 함께 배움.

## 8. 그 외

- **잠금·실패 규칙은 User 엔티티의 도메인 메서드로** (recordLoginFailure/isLocked/resetLoginFailure): "5회에 10분"은 User 데이터의 규칙이므로 데이터 옆에 둔다. 변경 감지(dirty checking)로 save() 호출 없이 UPDATE.
- **RefreshToken.userId는 연관관계 대신 Long 값**: 토큰→유저로 객체 그래프를 탈 일이 없어 프록시·지연 로딩 비용을 들이지 않았다.
- **로그아웃은 멱등**: 이미 폐기·만료된 토큰이면 조용히 무시(ifPresent). "무효로 만들어 달라"는 요청이 이미 달성된 상태이므로.
