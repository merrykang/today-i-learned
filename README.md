# today-i-learned

2일 동안 배운 내용 기록

## 폴더 구분

- `dev/` — 실제 소스 코드 수정할 때 반영한 내용, 개발을 위한 설계, 기능 구현에 필요한 정의와 기획
- `ops/` — 서버 접속해서 사용한 명령어, 로그 보고 해결한 것, 인프라 관점으로 접근한 내용
- `security/` — 암호화·키·인증 등 보안 주제

## dev

- ["락"이라 불리는 두 가지 — 동시성 락(ShedLock)과 증분 집계 북마크는 다른 물건이다](dev/2026-11-30-incremental-aggregation-bookmark-vs-lock_1.md)
- [mvn package가 자꾸 jar를 내놓을 때 — packaging 기본값과 "배포 전 산출물 검증" 습관](dev/2026-11-30-maven-war-packaging-artifact-verification_1.md)
- [DB 이원화 환경에서 통계 집계 합치기 — 별도 테이블 + 멱등 적재 + 플래그 롤백](dev/2026-11-24-dual-zone-stat-aggregation_1.md)
- [DB 트랜잭션과 외부 부수효과(파일 배포) 분리 — AFTER_COMMIT의 두 축](dev/2026-11-11-after-commit-side-effect_1.md)
- [jsoup 새니타이저가 이미지 src만 조용히 지운 이유 — baseUri 함정](dev/2026-11-11-jsoup-baseuri-relative-src_1.md)
- [LocalDateTime 매핑이 AbstractMethodError로 터진 이유 — JDBC 프록시의 버전 격차](dev/2026-11-11-log4jdbc-abstractmethoderror_1.md)

## ops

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

- [HMAC 응답 검증은 "재직렬화한 JSON"이 아니라 "원문 바이트"로 해야 한다](security/2026-11-30-hmac-verify-raw-payload-not-reserialize_1.md)
- [검증기가 복수 키를 받으면 키 교체가 무중단이 된다 — 알고 보니 JWKS가 그 표준](security/2026-11-24-multi-key-verification-rotation_1.md)
- [RSA 키쌍은 "서버별"이 아니라 "신원별"로 만든다](security/2026-11-23-rsa-keypair-per-identity_1.md)
