# Index가 성능에 미치는 영향

- 요약: 인덱스는 적절히 쓰면 DB 성능을 크게 높이지만 지나치게 많이 사용하면 시스템에 부담이 됨

## 인덱스의 장점

- **검색 속도 향상**: 인덱스로 범위 탐색 가능하여 검색 속도 줄음. 인덱스가 없으면 Full Scan 해야함
- **서버 부하 감소**: 빠른 검색 → 쿼리 실행 시간 단축 → CPU·메모리 사용량 감소 → 서버 전반의 부하 감소. (커넥션 점유 시간도 줄어 커넥션 풀 고갈을 막는다)
- **대용량 데이터 지원**: 수백만 건 이상의 대용량 DB에서도 효율적인 검색 성능을 유지한다.

## 인덱스의 단점

- **추가 저장 공간 필요**: 원본 테이블과 별도의 저장 공간 필요. 데이터 늘어날수록 인덱스 크기도 커짐
- **쓰기 작업 성능 저하**: INSERT / DELETE / UPDATE 때마다 인덱스도 함께 갱신해야 하기 때문. 이 과정에서 발생하는 **오버헤드는 쓰기 성능을 저하시키는 주요 원인**이다. 테이블에 인덱스가 여러 개면 그만큼 더 심해진다.
- **인덱스가 너무 많으면 옵티마이저가 어떤 인덱스를 사용할지 결정하는 데 더 많은 시간을 소요하게 만듦**

## 성능 비교 예시

```sql
-- 인덱스 없음
SELECT * FROM product WHERE created_at > '2025-01-16';

-- 인덱스 있음
CREATE INDEX idx_product_created_at ON product(created_at);
SELECT * FROM product WHERE created_at > '2025-01-16';
```

- `created_at` 인덱스가 없으면 `product`의 모든 행을 처음부터 끝까지 스캔해 조건에 맞는 행을 찾는다. - `idx_product_created_at`으로 `'2025-01-16'`보다 큰 데이터를 바로 찾아간다.

> 💡 인덱스를 실제로 타는지는 `EXPLAIN`(실행 계획)으로 확인
> - `type: ALL` → Full Table Scan (인덱스 미사용)
> - `type: range`, `key: idx_product_created_at` → 인덱스 레인지 스캔
>
> 단, 조건에 해당하는 행이 전체의 상당 부분(대략 20~30% 이상)이면 옵티마이저가 "인덱스 탐색 + 행 조회를 반복하는 것보다 Full Scan이 싸다"고 판단해 인덱스를 쓰지 않을 수 있다.

```sql
EXPLAIN SELECT * FROM product WHERE created_at > '2025-01-16';
```

## 결론: 인덱스는 밸런스 게임
> ⭐ ✏️ **결국 프로젝트에서의 최종 목표: 최소한의 인덱스로 search 범위를 줄인다.**
>
> **인덱스는 결국 양자의 밸런스 게임이다.** 크기가 정해진 파이를 3조각으로 나누는 일과 같아서, A(조회 성능)를 키우면 B(쓰기 성능)·C(저장 공간)는 줄어들 수밖에 없다.

```text
        ┌──────── 고정된 파이 ────────┐
        │  A. 조회 성능  ↑              │
        │  B. 쓰기 성능  ↓  (인덱스 갱신) │
        │  C. 저장 공간  ↓  (인덱스 크기) │
        └──────────────────────────────┘
```

## References

- [MySQL 8.0 Reference Manual – Optimization and Indexes](https://dev.mysql.com/doc/refman/8.0/en/optimization-indexes.html)
- [MySQL 8.0 Reference Manual – EXPLAIN Output Format](https://dev.mysql.com/doc/refman/8.0/en/explain-output.html)
- [Use The Index, Luke – Insert, Delete and Update](https://use-the-index-luke.com/sql/dml)
