# User Table 설계

- 커머스 프로젝트 user 모듈의 DDL 작성하면서 설계했던 내용들 정리

```sql
CREATE TABLE users (
    id                 BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    email              VARCHAR(100) NOT NULL,
    password           VARCHAR(100) NOT NULL COMMENT 'BCrypt 해시',
    name               VARCHAR(50)  NOT NULL COMMENT '탈퇴 시 마스킹',
    phone              VARCHAR(20)  NOT NULL COMMENT '탈퇴 시 마스킹',
    role               VARCHAR(20)  NOT NULL DEFAULT 'USER',
    zip_code           VARCHAR(10)  NULL,
    address            VARCHAR(255) NULL,
    address_detail     VARCHAR(255) NULL,
    failed_login_count INT          NOT NULL DEFAULT 0,
    locked_until       DATETIME(6)  NULL,
    is_active          BOOLEAN      NOT NULL DEFAULT TRUE,
    withdrawn_at       DATETIME(6)  NULL,
    created_at         DATETIME(6)  NOT NULL,
    updated_at         DATETIME(6)  NOT NULL,
    UNIQUE KEY uk_users_email (email)
);
```

## 1. 탈퇴 = soft delete + 개인정보만 파기

- 탈퇴 시 행을 DELETE 하지 않고, `is_active=false`, `withdrawn_at` 기록 후 식별 가능한 필드만 덮어쓴다.

```java
public void withdraw() {
    this.isActive = false;
    this.withdrawnAt = LocalDateTime.now();
    this.name = "탈퇴회원";
    this.phone = null;
    this.email = "withdrawn_" + id + "@removed.local"; // UNIQUE 제약 유지용
    this.zipCode = null; this.address = null; this.addressDetail = null;
}
```

- 이유: 근거가 되는 두 요구가 서로 반대 방향이라서 절충점 찾은게 아래와 같음

- **개인정보보호법**: 목적 달성(탈퇴) 시 개인정보는 지체 없이 파기해야 한다.
- **전자상거래법 시행령**: 거래 기록은 보존 의무가 있다 — 계약·청약철회 기록 5년, 대금결제·재화 공급 기록 5년, 소비자 분쟁처리 3년.

표준 해법: **거래 기록(행과 user_id)은 남기고, 사람을 식별하는 필드만 파기(마스킹)**. 주문·결제 이력이 `user_id` 값을 참조하므로(모듈 간 FK 없이 ID만) 행을 지우면 고아 이력이 생기는 문제도 함께 해결된다. 마스킹 이메일에 id를 섞는 이유는 탈퇴자가 2명 이상일 때 UNIQUE 충돌을 피하기 위해서다.

## 2. 로그인 잠금: failed_login_count + locked_until 두 컬럼이 모두 필요한 이유

- 유사해보이는 2개 컬럼이 왜 둘 다 필요한지 이해가 안 됐음
- 이유: 역할이 다르다 — 하나는 **잠금까지의 진행도**, 하나는 **잠금 해제 시각**.

- count만 있으면: 5회 도달 후 "언제까지 잠글지" 표현할 곳이 없다 (영구 잠금 or 수동 해제).
- locked_until만 있으면: 1~4회 누적 상태를 기억할 곳이 없어 "5회 연속 실패 시 잠금" 규칙을 구현할 수 없다.

흐름: 실패 → count+1 → 5회면 `locked_until = now + 30분`, count 리셋 → 로그인 시도 시 `locked_until > now`면 비밀번호 검증 전에 거절 → 성공 시 count=0.
잠금을 **시각**으로 저장하면 해제가 "비교 한 번"으로 끝나서 별도 해제 배치가 필요 없다.

## 3. 이메일 UNIQUE는 2번 처리

- 서비스 계층: `existsByEmail()` → BusinessException(409) — 친절한 에러(UX용)
- DB 계층: `UNIQUE KEY uk_users_email` — 동시 가입 레이스 컨디션의 최후 방어선(무결성용)

같은 이메일로 두 요청이 동시에 오면 서비스 검사를 둘 다 통과할 수 있고, 그때 DB 제약이 한쪽을 거부한다.

## 4. refresh_token을 테이블로 관리하는 이유

- 내 생각: jwt 쓰면 서버가 상태 관리 하지 않아 이점이 있다고 했는데 왜 리프레쉬 토큰 관리하는 테이블을 두는건지 이해가 안 됐음
- **Access token(수명 분 단위)**: 서버에 저장하지 않는다. 서명 검증만으로 끝나 stateless의 확장성 이득을 챙긴다. 탈취돼도 피해 시간이 짧다.
- **Refresh token(수명 주 단위)**: 어디에도 저장하지 않으면 **무효화할 방법이 없다**. 로그아웃·비밀번호 변경·탈퇴·탈취 감지 시에도 몇 주간 유효한 토큰이 떠돌게 된다. 그래서 서버 장부(테이블)에 기록하고, 갱신 요청마다 대조하며, `revoked_at`을 채우는 것으로 즉시 회수한다.

```sql
CREATE TABLE refresh_token (
    id         BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    user_id    BIGINT       NOT NULL,
    token_hash VARCHAR(255) NOT NULL,          -- 원문 대신 해시 (DB 유출 대비)
    expires_at DATETIME(6)  NOT NULL,
    revoked_at DATETIME(6)  NULL,              -- 로그아웃·비밀번호 변경 시 채움 = 즉시 무효화
    created_at DATETIME(6)  NOT NULL,
    UNIQUE KEY uk_refresh_token_hash (token_hash),
    CONSTRAINT fk_refresh_token_user FOREIGN KEY (user_id) REFERENCES users (id)
);
```

Redis(TTL 자동 만료) 대안도 있으나, 이력·감사가 남고 "비밀번호 변경 + 전체 revoke"를 한 트랜잭션으로 묶을 수 있으며 갱신 트래픽이 미미해 이 규모에선 테이블을 선택했다.

## 5. DDL 스타일: PK는 인라인, 이름 쓸 제약은 테이블 레벨

- 단일 컬럼 제약은 인라인과 테이블 레벨이 기능상 동일하다.
- 그래도 UNIQUE·FK·CHECK는 테이블 레벨에 **이름을 붙여** 선언한다: 1) 관례임. 2) 에러 메시지에 이름이 그대로 나오고(`Duplicate entry ... for key 'users.uk_users_email'`), 3) Flyway처럼 마이그레이션을 쌓는 방식에서 나중에 `DROP KEY uk_users_email`로 다룰 수 있다. 4) 복합 제약은 어차피 테이블 레벨만 가능하므로 통일성도 좋다.
- PK는 이름을 쓸 일이 없어 인라인(`BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY`)으로 간결하게.

## References

- [찾기쉬운 생활법령정보 — 전자상거래 기록 보존](https://www.easylaw.go.kr/CSA/template/hwp/csm/2985/2-3-2-1/parsed/content.view.html)
- [온라인몰 거래기록 보존기간 구분 정리](https://thecheck.co.kr/?p=6121)
