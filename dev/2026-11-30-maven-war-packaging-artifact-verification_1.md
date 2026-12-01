# mvn package가 자꾸 jar를 내놓을 때 — packaging 기본값과 "배포 전 산출물 검증" 습관

## Problem / Situation

레거시 웹 배치 모듈을 `mvn clean package`로 빌드했더니 WAR가 아니라 JAR가 나왔다. 같은 명령을 반복해도 결과는 같았고, 한편 서버에 배포한 뒤 새로 추가한 엔드포인트는 계속 404였다.

## Why

- **Maven packaging의 기본값은 `jar`다.** pom.xml에 `<packaging>` 선언이 없으면 war-plugin이 동원되지 않는다. 이 프로젝트는 그동안 IDE(IntelliJ)의 아티팩트 기능(out/ 디렉터리)으로 WAR를 만들어 배포해 왔기 때문에 pom에는 packaging이 선언된 적이 없었던 것 — 빌드 경로가 IDE에서 CLI로 바뀌는 순간 드러난 레거시의 흔적이다.
- **404의 원인은 코드가 아니라 서버에 떠 있는 구버전 WAR였다.** 빌드가 잘못됐거나 옛 산출물을 배포하면, 코드는 맞는데 서버에는 그 코드가 없는 상태가 된다. 이 유형의 장애는 "코드를 아무리 봐도 문제가 없다"는 점이 특징이라, 산출물을 의심하는 습관이 없으면 오래 헤맨다.

## Solution

1. pom을 war 패키징으로 전환. 웹 리소스가 표준 위치(`src/main/webapp`)가 아니면 `warSourceDirectory`로 지정한다:

```xml
<packaging>war</packaging>
...
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-war-plugin</artifactId>
            <version>3.4.0</version>
            <configuration>
                <!-- web.xml 등 웹 리소스가 표준 위치가 아닌 web/ 에 있음 -->
                <warSourceDirectory>web</warSourceDirectory>
            </configuration>
        </plugin>
    </plugins>
</build>
```

2. **배포 전 산출물 검증을 습관화.** "빌드 성공"은 "내 변경이 들어갔다"를 의미하지 않는다. 산출물 안을 직접 확인한다:

```bash
# 신규 파일이 WAR에 들어갔는가
unzip -l target/<artifact>.war | grep -i <신규키워드>

# 클래스 바이트코드에 신규 식별자가 있는가 (텍스트 grep으로 충분)
unzip -p target/<artifact>.war WEB-INF/classes/<패키지경로>/<Controller>.class | grep -ac <신규키워드>

# 설정 파일의 변경값이 들어갔는가
unzip -p target/<artifact>.war WEB-INF/config/<설정파일>.xml | grep <변경값>
```

0이 나오면 배포해 봐야 404다 — 서버에 가기 전에 여기서 끊는 것이 핵심이다.

교훈: "코드 수정 → 빌드 → 배포" 사이에는 "산출물에 정말 들어갔나"라는 검증 단계가 숨어 있다. 레거시에서 빌드 경로(IDE ↔ CLI)가 이원화되어 있을수록 이 단계가 생략되기 쉽고, 404·미반영류 장애의 절반은 여기서 나온다.

## References

- [Maven POM Reference — packaging](https://maven.apache.org/pom.html#packaging)
- [Apache Maven WAR Plugin](https://maven.apache.org/plugins/maven-war-plugin/)
