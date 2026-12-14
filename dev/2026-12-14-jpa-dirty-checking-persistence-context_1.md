# 변경 감지(Dirty Checking)
## 동작
- `@Transactional` 메서드에서 엔티티를 조회한 뒤 필드만 바꿨는데, `save()`도 `flush()`도 호출하지 않았는데 UPDATE가 나갈 수 있음

```java
@Transactional
public void rename(Long id, String name) {
    Member m = memberRepository.findById(id).orElseThrow(); // ① 조회 → 영속 상태
    m.changeName(name);                                     // ② 값 변경
}                                                           // ③ 커밋 직전 flush → UPDATE
```
- 조건은 **트랜잭션 안 + 영속(managed) 상태 엔티티** 두 가지뿐이다. API의 HTTP 메서드(GET/POST/PUT)와는 무관.
- `flush()`를 명시적으로 부를 필요 없다. 기본 FlushMode(AUTO)에서는 커밋 직전에 자동으로 flush된다.

## Why — 스냅샷 비교
- 엔티티가 영속성 컨텍스트에 올라갈 때 Hibernate가 필드 값의 **스냅샷**을 따로 저장해 둔다.
- flush 시점에 영속 엔티티 전부를 스냅샷과 비교하고, 달라진 엔티티에 대해 UPDATE를 만들어 실행한다.

## 누가 하나 — JPA / EntityManager / Hibernate
| | 역할 |
| --- | --- |
| JPA | 명세 정의 (동작 규칙만, 구현 없음) |
| EntityManager | 그 명세의 인터페이스 |
| Hibernate | 실제 구현체 — `SessionImpl`이 EntityManager를 구현 |
- 따라서 엔티티를 영속성 컨텍스트에 올리고, 변경 감지를 실행하는 주체: Hibernate

## 영속성 컨텍스트
- EntityManager 안에 있는 엔티티 저장소. JVM 힙에 있으므로 **1차 캐시** 역할을 한다.
- Spring 기본 설정에서는 **트랜잭션 1개당 영속성 컨텍스트 1개**.
- 같은 트랜잭션에서 같은 엔티티를 다시 조회하면 DB에 다시 가지 않는다 — 단, **식별자(PK)로 조회할 때만**
  (`find()`, `findById()`). JPQL·`findByName()` 같은 쿼리는 항상 DB로 나가고, 결과가 이미 컨텍스트에
  있는 엔티티면 DB 값은 버리고 기존 인스턴스를 돌려준다.

## 주의
- `@Transactional(readOnly = true)`에서는 Spring이 flush를 끄기 때문에 값을 바꿔도 반영되지 않는다.
- 준영속(detached) 엔티티 — 트랜잭션 밖에서 받은 객체, DTO에서 만든 객체 — 는 변경 감지 대상이 아니다. 진짜 db에서 조회한 데이터만 해당됨

## References

- [Hibernate User Guide — Flushing](https://docs.jboss.org/hibernate/orm/5.2/userguide/html_single/chapters/flushing/Flushing.html)
- [Vlad Mihalcea — The anatomy of Hibernate dirty checking mechanism](https://vladmihalcea.com/the-anatomy-of-hibernate-dirty-checking/)
