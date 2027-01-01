# 로그인 API 기술적 결정 사항 — JWT + Refresh Token 설계

커머스 프로젝트 로그인 API(USR-02: 로그인·토큰 재발급·로그아웃)를 구현하며 내린 결정들과 그 근거. 요구사항: JWT 발급, 5회 연속 실패 시 10분 잠금(423), 만료 Access Token 401 + Refresh로 재발급.

## 1. Access Token = JWT, Refresh Token = 불투명 랜덤 문자열

두 토큰의 역할이 달라서 형태도 다르게 했다.

| | Access Token | Refresh Token |
|---|---|---|
| 형태 | JWT (HS256, jjwt 0.13.0) | SecureRandom 32바이트 → Base64URL 43자 |
| 검증 | 서명 + exp만 확인, **DB 안 감** | **DB가 진실의 원천** (조회·폐기) |
| 수명 | 30분 | 14일 |
| 강제 만료 | 불가능 (stateless의 대가) | 가능 (revoked_at) |

- JWT는 필요한 정보(sub=userId, role)를 토큰이 직접 들고 다녀서 매 요청 DB 조회가 없다. 대신 발급 후엔 서버가 회수할 수 없다.
- 그 회수 불가능을 보완하는 게 DB 관리형 refresh token이다. 빠른 검증(access)과 강제 만료 능력(refresh)을 토큰 두 개에 나눠 담았다.
- Refresh는 어차피 DB에서 조회하므로 서명(JWT)이 필요 없다 → 고엔트로피 랜덤 값이면 충분.

## 2. Refresh Token은 SHA-256 해시만 저장

```java
refreshTokenRepository.save(RefreshToken.builder()
        .tokenHash(sha256(rawToken))   // 원문은 클라이언트만 갖는다
        ...
```

- 만에 하나 DB가 유출되더라도 해시에서 원문을 역산할 수 없으므로 저장된 값으로는 인증이 불가능하다.
- **왜 BCrypt가 아니라 SHA-256인가**: BCrypt는 salt 때문에 같은 입력도 매번 다른 해시가 나와 `findByTokenHash` 조회가 불가능하다. 비밀번호(사람이 만든 저엔트로피 값)는 느린 해시로 보호해야 하지만, 2^256 경우의 수인 랜덤 토큰은 추측이 불가능하므로 빠르고 결정적인 해시면 된다. **"저엔트로피 비밀은 느린 해시, 고엔트로피 토큰은 빠른 해시"**.

## 3. Refresh Token Rotation

재발급(reissue) 시 사용한 토큰은 `revoke()`하고 새 토큰을 발급한다. 토큰 하나가 노출되더라도 유효한 시간 창을 좁히고, 폐기된 토큰으로 들어오는 요청(정상 흐름에선 없어야 함)을 이상 징후로 탐지할 수 있다. 폐기는 DELETE가 아니라 `revoked_at` 시각 기록(soft delete) — 폐기 시점 추적과 이상 탐지가 가능하다.

## 4. 계정 잠금: boolean이 아니라 시각(locked_until)으로

```java
public boolean isLocked() {
    return lockedUntil != null && LocalDateTime.now().isBefore(lockedUntil);
}
```

`is_locked` boolean으로 설계하면 10분 뒤 풀어줄 스케줄러나 해제 코드가 필요하고, 그게 빠지면 영구 잠금 계정이 생긴다. 해제 예정 시각을 저장하고 판정 시점에 비교하면 **아무 UPDATE 없이 저절로 풀린다**. refresh token의 expires_at, 쿠폰 유효기간도 같은 패턴 — **"시간이 지나면 변하는 상태는 boolean이 아니라 기준 시각으로 저장한다"**.

## 5. 실패 카운트와 트랜잭션 롤백의 충돌 해결

```java
@Transactional(noRollbackFor = BusinessException.class)
public AuthLoginResponse login(...) {
```

비밀번호가 틀리면 failed_login_count를 올리고 예외(401)를 던지는데, `@Transactional`은 RuntimeException에 전체 롤백이 기본이라 **카운트 증가까지 되돌아가 잠금이 영원히 안 걸리는** 함정이 있다. `noRollbackFor`로 "예외는 던지되 커밋은 유지"를 만들었다.

## 6. 로그인 실패 사유를 구분하지 않는 단일 401 응답

"이메일 없음"과 "비밀번호 틀림"을 같은 401 LOGIN_FAILED 하나로 응답한다. 구분해서 알려주면 로그인 폼이 특정 이메일의 가입 여부를 확인해주는 통로(계정 열거)가 되고, 이는 실존 계정만 노린 공격과 그 서비스를 사칭한 맞춤 피싱의 재료가 된다. 인지하고 수용한 트레이드오프: 회원가입의 409 DUPLICATE_EMAIL은 같은 정보를 드러낸다(대규모 서비스는 이메일 인증 방식으로 가린다). BCrypt 비교를 건너뛰는 실패 경로는 응답 시간이 빨라 구분 단서가 될 수 있다는 점(타이밍 부채널)도 인지하고 있으며, 프로젝트 규모상 더미 비교까지는 적용하지 않았다.

## 7. 시크릿 주입 설계와 WeakKeyException이 잡아준 사고

`jwt.secret: ${JWT_SECRET}`으로 두고 로컬은 gitignore된 application-local.yml(local 프로필), 운영은 환경변수(k8s Secret)로 주입하는 구조. 실제로 local 프로필 없이 기동했을 때 **미해석 플레이스홀더 문자열 `${JWT_SECRET}`(정확히 13바이트=104비트)이 키로 쓰이며 WeakKeyException으로 기동이 거부**됐다 — jjwt가 RFC 7518의 최소 키 길이(256비트)를 강제한 덕에 약한 키로 조용히 돌아가는 사고가 배포 전에 잡힌 것. "시크릿이 없으면 뜨지 않는다"는 fail-fast가 의도대로 동작한 사례.

## 8. 그 외

- **잠금·실패 규칙은 User 엔티티의 도메인 메서드로** (recordLoginFailure/isLocked/resetLoginFailure): "5회에 10분"은 User 데이터의 규칙이므로 데이터 옆에 둔다. 변경 감지(dirty checking)로 save() 호출 없이 UPDATE.
- **RefreshToken.userId는 연관관계 대신 Long 값**: 토큰→유저로 객체 그래프를 탈 일이 없어 프록시·지연 로딩 비용을 들이지 않았다.
- **토큰은 body로만** (@RequestBody): URL 쿼리 파라미터는 액세스 로그·히스토리에 평문으로 남는다.
- **로그아웃은 멱등**: 이미 폐기·만료된 토큰이면 조용히 무시(ifPresent). "무효로 만들어 달라"는 요청이 이미 달성된 상태이므로.
- **테스트가 실제 버그를 잡음**: `passwordEncoder.matches`의 `!` 누락(인증이 정반대로 도는 버그)을 단위 테스트 4건의 실패로 발견. ArgumentCaptor로 "저장된 값이 해시를 거쳤는지"를 검증하는 테스트는 원문 저장 회귀도 막는다.
