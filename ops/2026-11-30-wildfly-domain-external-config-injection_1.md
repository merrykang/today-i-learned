# WildFly 도메인 모드에서 외부 설정 주입 — host-slave.xml 직접 편집은 유실된다

## Problem / Situation

레거시 Spring(XML 설정) 배치 모듈에 서버별로 다른 설정값(기능 플래그, API 주소, 개인키 경로)을 외부 파일로 주입해야 했다. 처음 시도는 "JVM 시스템 프로퍼티(`-Dbatch.classpath=<경로>`)를 host-slave.xml에 추가"하는 것이었는데, 두 가지 벽에 부딪혔다.

1. **편집이 사라진다.** host-slave.xml을 vi로 고쳐도 다음에 보면 원래대로 돌아가 있었다.
2. 고쳐졌다 해도 **Host Controller 재기동이 필요**해서, 같은 HC 아래의 다른 서비스 인스턴스까지 영향 범위에 들어간다.

## Why — WildFly 도메인 모드의 설정 파일은 "HC의 메모리가 원본"이다

- 도메인 모드에서 host-slave.xml은 **Host Controller(HC)가 기동할 때 1회** 읽는다. 이후 설정의 원본은 HC 메모리이고, HC는 상태 변경 시 그 메모리 내용을 파일로 **되쓴다**. 그래서 HC가 떠 있는 동안 파일을 직접 편집하면 HC가 자기 메모리 기준으로 덮어써 편집이 유실된다.
- 올바른 변경 경로는 jboss-cli(관리 API)를 통하는 것이고, 파일을 직접 고치려면 HC를 내린 상태에서 해야 한다. 어느 쪽이든 반영에는 HC 재기동이 필요하다.
- 추가 함정: 인스턴스(서버) 재기동 ≠ HC 재기동. 인스턴스만 수십 번 재기동해도 host-slave.xml은 다시 읽히지 않는다. 또한 jvm 블록을 어설프게 추가하면 그룹에서 상속받던 힙 설정(예: 2g)이 블록의 기본값(256m 등)으로 축소되는 지뢰도 있다.

## Solution — Spring property-placeholder에 "고정 경로"를 추가해 JVM 옵션 자체를 없앤다

애플리케이션 쪽에서 설정 파일을 찾아가게 하면 WAS 설정을 건드릴 필요가 없다:

```xml
<!-- 설정 우선순위(뒤가 우선): classpath 기본값 < 고정 경로 -->
<context:property-placeholder
        location="classpath:/config.properties,file:/app/<module>/config/config.properties,file:${batch.classpath:__not_set__}/config.properties"
        ignore-resource-not-found="true"/>
```

- **classpath 기본값**: WAR 안에 안전한 기본값(플래그 off, 빈 경로)을 넣어 둔다. 외부 파일이 없는 환경(로컬 개발 등)에서도 placeholder 해석 실패로 기동이 죽는 일이 없게 하는 안전망.
- **고정 경로**: 서버마다 `/app/<module>/config/config.properties`를 두면 JVM 옵션·HC 재기동 없이 서버별 값이 주입된다. `location`은 뒤에 올수록 우선하므로 외부 파일이 classpath 기본값을 덮는다.
- **`ignore-resource-not-found="true"`**: 목록 중 없는 파일은 조용히 건너뛴다. 마지막의 `${batch.classpath:__not_set__}` 항목은 비상용 JVM 옵션 경로를 남겨둔 것(기본값 `__not_set__` 덕에 미설정 시 무해).

## 운영 체크리스트 — "기동 시 1회 로드" 원칙

이 구조에서 설정 파일과 (설정이 가리키는) 키 파일은 **인스턴스 기동 시점에 1회만** 로드된다. 따라서:

- 파일을 고친 뒤에는 반드시 **인스턴스 재기동** (HC는 불필요)
- 파일 소유자는 "폴더 주인"도 root도 아니고 **인스턴스 기동 계정** 기준으로. `chmod 600`은 소유자만 읽을 수 있으므로, root 소유 600이면 애플리케이션이 조용히 못 읽는다 (실제로 개인키가 root 소유라 로드 실패 → 기능 비활성 상태로 뜬 적 있음)
- 기동 계정 확인: `ps -o user:20= -p $(pgrep -f "Server:<인스턴스명>" | head -1)` — `user:20=` 없이 보면 계정명이 8자에서 절단되어 다른 계정처럼 보인다

```bash
sudo chown -R <기동계정>:<기동계정> /app/<module>/config
sudo chmod 700 /app/<module>/config
sudo chmod 600 /app/<module>/config/config.properties
```

교훈: 설정 주입 문제를 "WAS 설정을 어떻게 고치느냐"로 풀면 WAS의 수명주기(HC 재기동, 파일 되쓰기)에 묶인다. 애플리케이션이 고정 경로의 외부 파일을 읽게 뒤집으면 배포·롤백 단위가 "파일 교체 + 인스턴스 재기동"으로 단순해진다.

## References

- [WildFly Admin Guide — Domain Setup](https://docs.wildfly.org/26/Admin_Guide.html#Domain_Setup)
- [Spring Framework — PropertySourcesPlaceholderConfigurer](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/support/PropertySourcesPlaceholderConfigurer.html)
