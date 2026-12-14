# 세션 로그인 흐름

## 1. 브라우저 ↔ 서버

**① 로그인 요청**

```txt
브라우저: POST /api/auth/login  (email, password)
서버:   1. 이메일·비밀번호 검증 (AuthenticationManager)
        2. 인증 결과(Authentication)를 SecurityContext에 담기
        3. SecurityContextRepository.saveContext(context, request, response) → 세션에 저장
        4. 응답 헤더 Set-Cookie: JSESSIONID=abc123
        5. 로그인 유저 정보 응답
```

**② 로그인 이후 요청**

```txt
브라우저: GET /api/...   (Cookie: JSESSIONID=abc123 — 브라우저가 자동으로 붙임)
서버:   JSESSIONID로 세션 조회 → 세션 안의 SecurityContext 복원 → 로그인 사용자로 API 처리
```

복원은 `SecurityContextHolderFilter`가 매 요청마다 `SecurityContextRepository`에서 읽어 해 준다.

## 1-1. 실제 코드 — AuthService.login()

```java
@Service
@RequiredArgsConstructor
public class AuthService {
    private final AuthenticationManager authenticationManager;
    private final SecurityContextRepository securityContextRepository;
    private final UserService userService;

    public AuthResponse login(AuthLoginRequest dto, HttpServletRequest request, HttpServletResponse response) {
        // 1. 이메일, 비밀번호 검증
        Authentication authentication;
        try {
            authentication = authenticationManager.authenticate(
                    UsernamePasswordAuthenticationToken.unauthenticated(dto.getEmail(), dto.getPassword()));
        } catch (AuthenticationException e) {
            throw new DomainException(DomainExceptionCode.LOGIN_FAILED);
        }

        // 2. 인증 정보를 SecurityContext 에 담기
        SecurityContext context = SecurityContextHolder.createEmptyContext();
        context.setAuthentication(authentication);
        SecurityContextHolder.setContext(context);

        // 3. 세션에 저장
        securityContextRepository.saveContext(context, request, response);

        // 5. 로그인 유저 정보 응답
        CustomUserDetails principal = (CustomUserDetails) authentication.getPrincipal();
        User user = userService.getUserEntity(principal.getUserId());
        return AuthResponse.from(user);
    }
}
```

4번(Set-Cookie)은 코드에 없다. `saveContext()` 안에서 세션이 새로 만들어지면 서블릿 컨테이너(Tomcat)가
응답에 `JSESSIONID` 쿠키를 붙인다.

## 1-2. saveContext()의 세 인자는 각각 무엇인가

- 세션에 저장되는 건 **SecurityContext 하나**뿐이다(세션 속성 `SPRING_SECURITY_CONTEXT`).
  request·response는 저장 대상이 아니다.
- `HttpServletRequest` — 여기서 `request.getSession()`으로 세션을 꺼내거나 새로 만든다. 저장소 역할.
- `HttpServletResponse` — 인터페이스 공통 시그니처라 받는다. 세션 방식에서는 직접 쓰지 않고,
  쿠키 등 응답에 써야 하는 다른 저장소 구현체를 위해 존재한다.
- Spring Security 6부터는 이 저장을 **직접 호출해야 한다.** 5까지는 필터가 자동 저장했지만,
  6의 `SecurityContextHolderFilter`는 읽기만 한다. 위 코드에서 `saveContext()`를 빼면 다음 요청에서
  로그인이 풀린다.

SecurityConfig에서 저장소를 세션 방식으로 지정하고, 같은 빈을 AuthService에서 주입받아 쓴다.
읽는 쪽(필터)과 쓰는 쪽(AuthService)이 같은 저장소를 봐야 하기 때문이다.

```java
http.securityContext(context -> context
        .securityContextRepository(securityContextRepository()))
    .sessionManagement(session -> session
        .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED));

@Bean
public SecurityContextRepository securityContextRepository() {
    return new HttpSessionSecurityContextRepository();
}
```

세션에 들어가는 객체 안에 principal(`CustomUserDetails`)이 있으므로 `Serializable`을 구현해 둔다.

## 2. 서버 내부 호출 흐름

```txt
① authService.login()
 └ ② authenticationManager.authenticate(token)      ← 내 코드가 직접 호출하는 마지막 단계
    └ ③ ProviderManager                             (AuthenticationManager의 실제 구현체)
       └ ④ DaoAuthenticationProvider                (아이디·비밀번호 방식 담당)
          ├ 1) customUserDetailsService.loadUserByUsername()  — 유저 조회
          ├ 2) passwordEncoder.matches()                      — 비밀번호 비교
          └ 3) 성공: 인증된 Authentication 반환 / 실패: AuthenticationException
```

1)에서 호출되는 실제 코드:

```java
@Service
@RequiredArgsConstructor
public class CustomUserDetailsService implements UserDetailsService {
    private final UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        User user = userRepository.findByEmail(email)
                .orElseThrow(() -> new UsernameNotFoundException("User not found with email: " + email));
        return new CustomUserDetails(user.getId(), user.getEmail(), user.getPassword());
    }
}
```

## 2-1. 왜 email, password를 그냥 넘기지 않고 토큰으로 감싸나

- `authenticate()`의 파라미터 타입이 `Authentication`이라 문자열을 직접 못 넘긴다.
  "검증 전 요청"도 Authentication 객체로 표현한다.
- `unauthenticated()`는 `isAuthenticated() = false`인 토큰을 만든다 → "아직 검증 안 된 입력값".
  인증에 성공하면 Provider가 `authenticated(principal, credentials, authorities)`로 만든
  **새 토큰**(principal = `CustomUserDetails`, 권한 `ROLE_USER` 포함)을 돌려준다.
  그래서 login()에서 `authentication.getPrincipal()`을 `CustomUserDetails`로 캐스팅할 수 있다.
- 토큰 타입이 Provider 선택 기준이기도 하다. ProviderManager는 `supports(토큰 클래스)`가 true인
  Provider에게 넘기는데, `UsernamePasswordAuthenticationToken`을 받는 게 `DaoAuthenticationProvider`다.

## 2-2. CustomUserDetailsService가 자동 연결되는 이유

```java
@Bean
public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
    return config.getAuthenticationManager();
}

@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

`config.getAuthenticationManager()`가 AuthenticationManager를 만들 때, Spring이 등록된
`UserDetailsService` 구현체 빈(`@Service CustomUserDetailsService`)과 `PasswordEncoder` 빈을
`DaoAuthenticationProvider`에 자동으로 넣어 등록한다. 그래서 내 코드에는 둘을 잇는 코드가 없다.

## References

- [Spring Security — Persisting Authentication](https://docs.spring.io/spring-security/reference/servlet/authentication/persistence.html)
- [Spring Security 6 Migration — Require Explicit Saving of SecurityContext](https://docs.spring.io/spring-security/reference/6.5/migration/servlet/session-management.html)
- [Spring Security — Username/Password Authentication (커스텀 로그인 컨트롤러 예시)](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/index.html)
- [UsernamePasswordAuthenticationToken API](https://docs.spring.io/spring-security/reference/api/java/org/springframework/security/authentication/UsernamePasswordAuthenticationToken.html)
