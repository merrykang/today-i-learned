# Product Table 설계

## Problem / Situation

- 스파르타 커머스 프로젝트 product 모듈의 DDL 작성하면서 설계했던 내용들 정리

- 테이블 구조는 두 층이다 — **현재 상태를 담는 본체(category–product–sku)** 와 본체에 매달린 **사건 로그(price_history, stock_history)**.

```text
category (self FK: parent_id)
   │ 1:N
product ──────────────┐
   │ 1:N              │ 1:N
  sku          product_price_history (append-only)
   │ 1:N
sku_stock_history (append-only)
```

## 1. product와 sku를 분리한 이유 — "실제로 팔리는 단위"

product는 "기본 청바지"라는 추상 상품이고, 재고가 있고 팔리는 건 "네이비/M" 같은 옵션 조합 = SKU(Stock Keeping Unit)다. product에 stock 컬럼 하나를 두면 "네이비/M은 품절, 네이비/L은 재고 있음"을 표현할 수 없다.

```sql
CREATE TABLE sku (
    id            BIGINT      NOT NULL AUTO_INCREMENT PRIMARY KEY,
    product_id    BIGINT      NOT NULL,
    sku_code      VARCHAR(50) NOT NULL,            -- 운영용 식별자 "JEAN-NAVY-M"
    option_values JSON        NULL,                 -- ["네이비","M"]
    stock         INT         NOT NULL,
    is_active     BOOLEAN     NOT NULL DEFAULT TRUE, -- 옵션 변경으로 사라진 조합은 soft delete
    version       BIGINT      NOT NULL DEFAULT 0,    -- 낙관적 락
    ...
    UNIQUE KEY uk_sku_code (sku_code),
    CONSTRAINT fk_sku_product FOREIGN KEY (product_id) REFERENCES product (id),
    CONSTRAINT chk_sku_stock CHECK (stock >= 0)
);
```

- `version`: 두 주문이 같은 SKU를 동시 차감할 때 낙관적 락으로 충돌 감지 (낙관적 vs 비관적 vs Redis 비교 실험 예정).
- `CHECK (stock >= 0)`: 동시성 버그로 재고가 음수가 되는 것을 막는 DB 최후 방어선.
- 사라진 옵션 조합은 DELETE가 아니라 `is_active = false` — 과거 주문이 그 SKU id를 참조하므로.

## 2. 이력 테이블은 append-only

비기능 요구 "추적성" 구현. 가격 변경·재고 변동이 일어날 때마다 한 줄씩 적는다.

- `product_price_history(before_price, after_price, changed_by, changed_at)`: 가격 분쟁·감사 대응. "주문할 땐 29,000원이었는데요?"에 증거로 답한다.
- `sku_stock_history(change_amount, stock_after, reason, order_id)`: 재고 변동 추적
- 이력 테이블에는 updated_at이 없다 — 한 번 쓰면 수정하지 않는 데이터라는 의도의 표현.
- `changed_by`(관리자 user_id), `order_id`(주문 id)는 **FK 없이 값만** 보관 — 모듈 간 FK·조인 금지 규칙이 테이블에 나타나는 지점. 나중에 결제 모듈을 별도 서비스·DB로 분리할 때 테이블을 그대로 들고 나갈 수 있다.

## 3. 목록 조회 복합 인덱스 — "동치 조건을 앞에, 정렬 컬럼을 뒤에"

목록 쿼리 모양: `WHERE status = 'ON_SALE' [AND category_id = ?] ORDER BY <정렬컬럼> LIMIT 20`.

```sql
KEY idx_product_list_latest (status, category_id, created_at),
KEY idx_product_list_price  (status, price),
KEY idx_product_list_sales  (status, sales_count)
```

- 복합 인덱스는 왼쪽 컬럼부터 정렬된 구조라, 앞 컬럼들을 동치(=)로 고정하면 남은 컬럼은 이미 정렬돼 있다 → filesort 없이 LIMIT 20만 읽고 끝.
- 정렬 기준이 3개(최신·가격·판매량)면 인덱스도 3개 — 하나의 인덱스는 하나의 정렬 순서만 제공한다. 대신 인덱스마다 쓰기 비용이 붙으므로 "자주 쓰는 쿼리에만".
- **한계 메모**: `(status, category_id, created_at)`은 카테고리 필터가 없는 전체 최신순 정렬은 못 받는다(카테고리별로만 정렬돼 있음). 구현 후 `EXPLAIN`으로 확인하고, `Using filesort`가 보이면 `(status, created_at)` 추가를 검토한다.

## 4. 카테고리 자기 참조 FK — 계층 구조

"카테고리(1) : 하위 카테고리(N)"도 1:N이고, 부모·자식이 같은 종류라 같은 테이블 안에서 `parent_id`가 자기 PK를 가리키게 한다. `parent_id NULL` = 최상위.

```sql
CREATE TABLE category (
    id        BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    parent_id BIGINT NULL,
    name      VARCHAR(100) NOT NULL,
    ...
    CONSTRAINT fk_category_parent FOREIGN KEY (parent_id) REFERENCES category (id)
);
```

- 장점: 단계를 늘려도 스키마 변경이 없다. 2단계 → 3단계 결정에도 DDL은 그대로.
- 비용: "모든 후손 찾기"는 MySQL 8의 `WITH RECURSIVE`가 필요. 깊이를 3단계로 제한하는 건 DDL이 아니라 서비스 검증 로직의 몫이다 (등록 시 부모의 깊이 확인).

## 5. DDL에서 1:N 관계 표기법

- FK 정의는 N쪽 스키마에 적어줌
- 자식이 부모 PK를 담는 FK 컬럼을 갖고, 1쪽에는 아무 표시도 없다. 컬럼 하나에 값 하나만 들어가므로 "부모가 자식 목록을 드는" 반대 방향은 불가능하다. 1:1은 FK + UNIQUE, N:M은 중간 테이블로 1:N 두 개로 쪼갠다. JPA의 `@OneToMany`는 객체 탐색 편의일 뿐, DB에 실존하는 것은 언제나 N쪽 FK 하나다.

## References

- [MySQL 8.4 Reference — Multiple-Column Indexes](https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html)
- [MySQL 8.4 Reference — WITH (Recursive CTE)](https://dev.mysql.com/doc/refman/8.4/en/with.html)
