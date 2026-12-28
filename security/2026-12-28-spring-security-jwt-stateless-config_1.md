# SecurityConfig 항목별 설명

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
                .csrf(AbstractHttpConfigurer::disable)      // 세션 쿠키를 안 쓰므로 CSRF 전제 없음
                .formLogin(AbstractHttpConfigurer::disable)
                .httpBasic(AbstractHttpConfigurer::disable)
                .sessionManagement(session ->
                        session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth.anyRequest().permitAll()); // TODO: 로그인 구현 후 조이기
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

## 항목별 설명

- **`SecurityFilterChain` 빈** — Spring Security는 모든 HTTP 요청을 필터 체인에 통과시킨다. 이 빈을 직접 정의하면 부트의 기본 설정(전부 차단 + 임시 비밀번호)이 실행되지 않음
- **`csrf.disable()`** — Cross-Site Request Forgery(사이트 간 요청 위조). CSRF 공격은 "브라우저가 세션 쿠키를 자동으로 실어 보내는 것"을 악용한다. JWT를 Authorization 헤더에 직접 담아 보내는 API는 그 전제가 성립하지 않으므로 끈다. 쿠키 세션 기반 웹이라면 끄면 안 된다.
- **`formLogin.disable()`** — 스프링 기본 HTML 로그인 페이지. JSON 로그인 API를 직접 만들 것이므로 끈다.
- **`httpBasic.disable()`** — 요청마다 `Authorization: Basic id:pw`를 보내는 방식. JWT로 대체하므로 끈다.
- **`sessionCreationPolicy(STATELESS)`** — jwt로 인증할거니까 아예 설정 끄지는 말고 stateless 로 만들기
- **`authorizeHttpRequests`** — URL별 접근 규칙. 지금은 `anyRequest().permitAll()`, 로그인 구현 후 `requestMatchers("/api/auth/**").permitAll().anyRequest().authenticated()`처럼 조인다.
- **`PasswordEncoder` (BCrypt)** — 비밀번호를 BCrypt 해시로 저장·검증하는 빈. 회원가입(encode)과 로그인(matches) 양쪽에서 주입받아 쓴다.

## Stateful vs Stateless

- **Stateful(세션)**: 세션(상태)의 주인이 서버. 즉 서버가 세션 관리. 로그인하면 서버가 "이 사람 로그인됨" 상태를 보관하고, 클라이언트에는 보관함 열쇠(JSESSIONID 쿠키)만 준다.
- **Stateless(JWT)**: 서버는 아무것도 모름. 로그인 때 서명된 토큰을 발급하고, 이후 매 요청이 토큰으로 스스로 신원을 증명한다. 서버를 여러 대로 늘려도(k8s Pod 스케일아웃) 세션 공유 문제가 없어 MSA와 궁합이 좋다.

## References

- [Spring Security Reference — Authentication Persistence and Session Management](https://docs.spring.io/spring-security/reference/servlet/authentication/session-management.html)
- [Spring Framework Reference — Controller Advice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html)
