# today-i-learned

2일 동안 배운 내용 기록

## 폴더 구분

- `dev/` — 실제 소스 코드 수정할 때 반영한 내용, 개발을 위한 설계, 기능 구현에 필요한 정의와 기획
- `ops/` — 서버 접속해서 사용한 명령어, 로그 보고 해결한 것, 인프라 관점으로 접근한 내용
- `security/` — 암호화·키·인증 등 보안 주제
- `msa/` — MSA 캡스톤(커머스) 프로젝트를 진행하며 정리한 내용. 안에서 다시 `dev/`, `ops/`, `security/`로 구분

## dev

- [B-Tree Index — INSERT·SELECT 동작 흐름](dev/2026-12-21-index-insert-select-flow_1.md)
- [Database Index — 개념과 B-Tree 동작 원리](dev/2026-12-21-index-concept-btree_1.md)
- [Index가 성능에 미치는 영향 — 장단점과 성능 비교](dev/2026-12-21-index-performance-impact_1.md)
- [변경 감지(Dirty Checking) — save() 없이 UPDATE가 나가는 이유](dev/2026-12-14-jpa-dirty-checking-persistence-context_1.md)
- [정산 건수 불일치는 쿼리 버그가 아니었다 — 두 시스템은 같은 "건수"를 다르게 센다](dev/2026-12-10-settlement-count-standard-mismatch_1.md)
- [첨부파일을 글보다 먼저 업로드하는 UX의 테이블 설계 — FK NULL 스테이징 + 고아 정리 배치](dev/2026-12-10-board-file-orphan-cleanup-design_1.md)
- ["락"이라 불리는 두 가지 — 동시성 락(ShedLock)과 증분 집계 북마크는 다른 물건이다](dev/2026-11-30-incremental-aggregation-bookmark-vs-lock_1.md)
- [mvn package가 자꾸 jar를 내놓을 때 — packaging 기본값과 "배포 전 산출물 검증" 습관](dev/2026-11-30-maven-war-packaging-artifact-verification_1.md)
- [DB 이원화 환경에서 통계 집계 합치기 — 별도 테이블 + 멱등 적재 + 플래그 롤백](dev/2026-11-24-dual-zone-stat-aggregation_1.md)
- [DB 트랜잭션과 외부 부수효과(파일 배포) 분리 — AFTER_COMMIT의 두 축](dev/2026-11-11-after-commit-side-effect_1.md)
- [jsoup 새니타이저가 이미지 src만 조용히 지운 이유 — baseUri 함정](dev/2026-11-11-jsoup-baseuri-relative-src_1.md)
- [LocalDateTime 매핑이 AbstractMethodError로 터진 이유 — JDBC 프록시의 버전 격차](dev/2026-11-11-log4jdbc-abstractmethoderror_1.md)

## ops

- [리버스 프록시 vs 프록시 의미 이해하기](ops/2026-12-31-forward-vs-reverse-proxy.md)
- [SQLite 이해](ops/2026-12-31-sqlite.md)
- [공통 오류코드 뒤의 원코드 역추적 — Txid 없이 siteId와 배포 이력으로 원인 커밋까지](ops/2026-12-10-trace-generic-error-code-to-root-cause_1.md)
- [WildFly 도메인 모드에서 외부 설정 주입 — host-slave.xml 직접 편집은 유실된다](ops/2026-11-30-wildfly-domain-external-config-injection_1.md)
- [네트워크 도달성은 계층으로 끊어 확인한다 — TCP → TLS → HTTP → WAS](ops/2026-11-30-layered-network-reachability-check_1.md)
- [ShedLock이 있다는 건 "배치가 어느 노드에서 돌지 모른다"는 뜻 — 방화벽은 전 노드에서 열어야 한다](ops/2026-11-23-shedlock-multinode-firewall_1.md)
- [같은 키로 OpenSSH는 되는데 JSch만 Auth fail — ed25519와 Java 11](ops/2026-11-11-jsch-ed25519-java11-auth-fail_1.md)
- [레거시 정적 데이터를 DB로 옮길 때 챙긴 네 가지](ops/2026-11-11-legacy-static-data-migration_1.md)
- [IP 기반 복호화 키 조회의 비결정성 버그 발견](ops/2026-11-05-ip-based-key-lookup-nondeterminism_1.md)
- [Lettuce setEagerInitialization(true)를 검토 후 적용하지 않은 이유](ops/2026-11-05-lettuce-eager-initialization_1.md)
- [Lettuce ReadFrom: MASTER_PREFERRED → MASTER로 바꾼 이유](ops/2026-11-05-lettuce-readfrom-master_1.md)
- [Lettuce: failover 후에도 요청이 계속 실패한 이유와 타임아웃 조합](ops/2026-11-04-redis-lettuce-command-timeout_1.md)

## security

- [세션 로그인 흐름 — 브라우저·서버 왕복과 Spring Security 내부 호출](dev/2026-12-14-spring-security-session-login-flow_1.md)
- [ML-KEM-768 하이브리드 결과 암호화 ① — 서버의 encapsulation과 KDF](security/2026-12-10-ml-kem-768-shake256-aes-gcm-server-encryption_1.md)
- [ML-KEM-768 하이브리드 결과 암호화 ② — SDK의 decapsulation, 태그 검증, zeroize](security/2026-12-10-ml-kem-768-shake256-aes-gcm-sdk-decryption_1.md)
- [서버 간 API 인증 — RSASSA-PSS 서명 + 시간 윈도우로 재전송 방지](security/2026-12-10-rsassa-pss-time-window-replay-prevention_1.md)
- [HMAC 응답 검증은 "재직렬화한 JSON"이 아니라 "원문 바이트"로 해야 한다](security/2026-11-30-hmac-verify-raw-payload-not-reserialize_1.md)
- [검증기가 복수 키를 받으면 키 교체가 무중단이 된다 — 알고 보니 JWKS가 그 표준](security/2026-11-24-multi-key-verification-rotation_1.md)
- [RSA 키쌍은 "서버별"이 아니라 "신원별"로 만든다](security/2026-11-23-rsa-keypair-per-identity_1.md)

## msa

### dev

- [로그인 API 구현에서 파생된 개념 정리 (Deep Dive) — 클레임, 설정 계층, 레이스 컨디션, 해시 선택, 트랜잭션 롤백, JPA Auditing](msa/dev/2027-01-01-login-api-deep-dive-concepts_1.md)
- [회원가입 API 구현 시 고려 사항 — 계층별 책임 분리, 필드 검증, 비밀번호 인코딩, 단위 테스트, 응답 컨벤션](msa/dev/2026-12-29-user-register-api.md)
- [Product 테이블 설계 — product·sku 분리, append-only 이력, 목록 조회 복합 인덱스](msa/dev/2026-12-28-product-table-design.md)
- [User 테이블 설계 — 탈퇴 처리, 로그인 잠금, refresh token 관리](msa/dev/2026-12-28-user-table-design.md)
- [스프링에서 의도된 동작 실패를 에러로 던지는 방법 — BusinessException과 전역 핸들러](msa/dev/2026-12-28-business-exception-vs-runtime-exception_1.md)

### security

- [로그인 API 기술적 결정 사항 — JWT + Refresh Token 설계](msa/security/2027-01-01-login-api-technical-decisions_1.md)
- [SecurityConfig 항목별 설명 — JWT Stateless 설정과 세션 방식 비교](msa/security/2026-12-28-spring-security-jwt-stateless-config_1.md)
