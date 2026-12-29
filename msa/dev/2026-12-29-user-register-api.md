# 회원가입 api 구현 시 고려 사항

## 1. 계층별 책임 분리

```text
api/UserController      HTTP만 안다: @Valid, 201, ApiResponse 봉투
application/UserService 흐름만 안다: 중복 검사 → 해시 → 저장
domain/User, Repository 규칙만 안다: 초기값 강제, 영속성
```

- 메서드 명, url 정하기
  - **URL에는 동사를 쓰지 않는다.** : 행위 이름(registerUser)은 메서드에만 쓰고, signup/login/logout/withdraw처럼 한 계열로 통일한다.
  - **DTO는 record로 만듦** : record는 불변이라 전 필드 private final 자동으로 달아줌. Jackson이 생성자 바인딩을 지원한다. JPA Entity는 기본 생성자·상태 변경·프록시 상속이 필요해 record가 될 수 없다. record엔 Lombok(@Getter, @FieldDefaults)이 필요 없다

## 2. 필드 검증을 dto, service, db에서 각각 하는 이유

```java
public record UserRegisterRequest(
        @NotBlank @Email @Size(max = 100) String email,   // @Size는 VARCHAR(100)과 짝
        @NotBlank @Pattern(regexp = "^(?=.*[A-Za-z])(?=.*\\d)(?=.*[^A-Za-z\\d]).{8,}$") String password,
        @NotBlank @Size(max = 50) String name,
        @NotBlank @Pattern(regexp = "^010-\\d{4}-\\d{4}$") String phone
) {}
```

- dto에서 길이 제약을 빼먹으면 150자 이메일이 INSERT까지 내려가 DB의 "Data too long"으로 터지고, 사용자 잘못인데 500으로 나간다. **@Size는 항상 DDL의 VARCHAR 길이와 짝을 맞춘다.**
- service 코드에서 아래처럼 추가 검증하는 것도 에러 발생 이유를 친절하게 알려주기 위함

```java
if (userRepository.existsByEmail(request.email())) {
    throw new BusinessException(ErrorCode.DUPLICATE_EMAIL);   // 409, UX용
}
```

## 3. 비밀번호 인코딩 위치: service

```java
User user = User.builder()
        .email(request.email())
        .password(passwordEncoder.encode(request.password()))  // BCrypt
        ...
```

- 인코딩 위치는 Service다. Controller가 하면 재사용이 안 되고, Entity가 하면 영속 계층이 보안 구현에 묶인다.

## 4. 단위 테스트 — DB 없이 로직만 증명

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    @Mock UserRepository userRepository;                        // 가짜 repository, given()으로 각본
    @Spy  PasswordEncoder passwordEncoder = new BCryptPasswordEncoder();  // 진짜 encoder: 해시가 실제로 돌아야 의미
    @InjectMocks UserService userService;                       // 진짜 service: 대상에 위 둘을 주입
```

- `given(repo.save(any())).willAnswer(inv -> inv.getArgument(0))` — "받은 걸 그대로 돌려줘라".
- `ArgumentCaptor`로 Service가 내부에서 만든 User를 낚아채 `getPassword()`가 평문과 다른지 검사 → 해시 저장 증명.
- 예외 테스트는 타입만이 아니라 **ErrorCode까지** 검사한다. "아무 예외나 나면 통과"하는 테스트는 버그를 못 잡는다:

## 5. 응답 컨벤션: @ResponseEntity vs @ApiResponse

- 성공 상태가 엔드포인트당 하나로 고정이면 : `@ResponseStatus(HttpStatus.CREATED)` + 봉투(`ApiResponse.ok(...)`) 직접 리턴
- 상태·헤더를 런타임에 정해야 할 때만 : `ResponseEntity` 
  - (예: 에러 핸들러는 ErrorCode마다 상태가 달라 ResponseEntity 필수, 201 + Location 헤더도 마찬가지).

## References

- [Spring Security Reference — Password Storage (BCrypt)](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)
- [Spring Framework Reference — Controller Advice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html)
