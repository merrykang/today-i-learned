# LocalDateTime 매핑이 AbstractMethodError로 터진 이유 — JDBC 프록시의 버전 격차

- 증상: MyBatis로 `LocalDateTime` 조회 시 `AbstractMethodError: ...ResultSetSpy.getObject(...)`. 드라이버는 분명 지원하는데도 발생
- 원인: 로깅용 **log4jdbc 프록시**가 JDBC 4.1의 `getObject(String, Class<T>)` 미구현. 인터페이스엔 있어 컴파일은 되지만 구현체에 없어 런타임에 터짐 → "드라이버 지원 ≠ 커넥션 체인 전체 지원", **체인에서 가장 낡은 놈이 상한선**
- 해결: `getTimestamp` 경유로 변환하는 호환 TypeHandler를 `@MappedTypes(LocalDateTime.class)`로 등록해 기본 핸들러 대체 — 호출부 수정 없이 전역 해결
- `AbstractMethodError` 자체가 단서: "인터페이스엔 있는데 이 구현체에 없다"는 뜻 → 범인은 거의 버전 어긋난 프록시·구버전 jar

교훈: 새 API는 드라이버가 아니라 프록시 체인의 최소 공통분모를 봐야 한다. 체인을 못 바꿀 땐 가장 오래된 API로 우회하는 어댑터가 가장 침습이 적다.
