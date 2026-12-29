# 회원가입 API 구현 시 고려한 것들 — 계층 분리, 이중 검증, 비밀번호 해시, 단위 테스트

## Problem / Situation

커머스 프로젝트의 첫 API로 회원가입(`POST /api/users`)을 구현하면서 내린 결정들. 요구사항: 중복 이메일 409, 비밀번호 규칙 위반 400, 성공 시 201.

## 1. 계층별 책임 분리

```text
api/UserController      HTTP만 안다: @Valid, 201, ApiResponse 봉투
application/UserService 흐름만 안다: 중복 검사 → 해시 → 저장
domain/User, Repository 규칙만 안다: 초기값 강제, 영속성
```

- **URL에는 동사를 쓰지 않는다.** `POST /api/users` 자체가 "회원 생성"이다. 행위 이름(registerUser)은 메서드에만 쓰고, signup/login/logout/withdraw처럼 한 계열로 통일한다.
- **DTO는 record, Entity는 class.** record는 불변(전 필드 private final 자동)이라 요청 스냅샷 운반에 맞고, Jackson이 생성자 바인딩을 지원한다. JPA Entity는 기본 생성자·상태 변경·프록시 상속이 필요해 record가 될 수 없다. record엔 Lombok(@Getter, @FieldDefaults)이 필요 없다 — 지우려던 보일러플레이트가 애초에 없다.

## 2. 검증은 두 겹, 역할이 다르다

**경계 검증 (DTO + Bean Validation)** — 스펙과 DB가 못 받는 입력을 문 앞에서 400으로 거절:

```java
public record UserRegisterRequest(
        @NotBlank @Email @Size(max = 100) String email,   // @Size는 VARCHAR(100)과 짝
        @NotBlank @Pattern(regexp = "^(?=.*[A-Za-z])(?=.*\\d)(?=.*[^A-Za-z\\d]).{8,}$") String password,
        @NotBlank @Size(max = 50) String name,
        @NotBlank @Pattern(regexp = "^010-\\d{4}-\\d{4}$") String phone
) {}
```

길이 제약을 빼먹으면 150자 이메일이 INSERT까지 내려가 DB의 "Data too long"으로 터지고, 사용자 잘못인데 500으로 나간다. **@Size는 항상 DDL의 VARCHAR 길이와 짝을 맞춘다.**

**무결성 검증 (Service + DB)** — 중복 이메일은 두 겹:

```java
if (userRepository.existsByEmail(request.email())) {
    throw new BusinessException(ErrorCode.DUPLICATE_EMAIL);   // 409, UX용
}
```

동시에 같은 이메일로 두 요청이 오면 둘 다 이 검사를 통과할 수 있다. 그때는 DB의 `UNIQUE KEY uk_users_email`이 한쪽을 거부한다. **애플리케이션 검사는 친절한 에러용, DB 제약은 레이스 컨디션의 최후 방어선.**

## 3. 비밀번호는 Service에서 해시

```java
User user = User.builder()
        .email(request.email())
        .password(passwordEncoder.encode(request.password()))  // BCrypt
        ...
```

- 인코딩 위치는 Service다. Controller가 하면 재사용이 안 되고, Entity가 하면 영속 계층이 보안 구현에 묶인다.
- Entity의 `@Builder private User(...)` 생성자에서 `role = USER`, `isActive = true` 초기값을 강제해, 깜빡하고 안 채운 상태로 저장되는 일을 막는다. setter는 두지 않는다.
- 함정: enum 필드에 `@Enumerated(EnumType.STRING)`을 빼먹으면 기본 ORDINAL(숫자) 저장이라 VARCHAR 컬럼과 충돌하고, enum 순서 변경 시 데이터가 오염된다.

## 4. 단위 테스트 — DB 없이 로직만 증명

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    @Mock UserRepository userRepository;                        // 완전한 가짜, given()으로 각본
    @Spy  PasswordEncoder passwordEncoder = new BCryptPasswordEncoder();  // 진짜: 해시가 실제로 돌아야 의미
    @InjectMocks UserService userService;                       // 진짜 대상에 위 둘을 주입
```

- `given(repo.save(any())).willAnswer(inv -> inv.getArgument(0))` — "받은 걸 그대로 돌려줘라".
- `ArgumentCaptor`로 Service가 내부에서 만든 User를 낚아채 `getPassword()`가 평문과 다른지 검사 → 해시 저장 증명.
- 예외 테스트는 타입만이 아니라 **ErrorCode까지** 검사한다. "아무 예외나 나면 통과"하는 테스트는 버그를 못 잡는다:

```java
assertThatThrownBy(() -> userService.registerUser(request))
        .isInstanceOf(BusinessException.class)
        .extracting(e -> ((BusinessException) e).getErrorCode())
        .isEqualTo(ErrorCode.DUPLICATE_EMAIL);
```

- import 함정: `assertThat`은 `org.assertj.core.api.Assertions`에서 static import (micrometer tck, hamcrest의 동명 메서드에 주의).

## 5. 응답 컨벤션

- 성공 상태가 엔드포인트당 하나로 고정이면 `@ResponseStatus(HttpStatus.CREATED)` + 봉투(`ApiResponse.ok(...)`) 직접 리턴 — 선언적이고 깔끔.
- 상태·헤더를 런타임에 정해야 할 때만 `ResponseEntity` (예: 에러 핸들러는 ErrorCode마다 상태가 달라 ResponseEntity 필수, 201 + Location 헤더도 마찬가지).

## References

- [Spring Security Reference — Password Storage (BCrypt)](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)
- [Spring Framework Reference — Controller Advice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html)
