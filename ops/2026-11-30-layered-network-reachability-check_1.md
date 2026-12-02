# 네트워크 도달성은 계층으로 끊어 확인한다 — TCP → TLS → HTTP → WAS

## Problem / Situation

새로 뚫은 방화벽 경로(배치 서버 → 타 존 admin의 nginx → WAS)가 실제로 통하는지 확인해야 했다. "curl 쳐보고 응답 오면 OK"로 뭉뚱그리면, 안 될 때 어느 구간이 문제인지 알 수 없고, 될 때도 "어디까지 도달했는지"를 과대평가하게 된다.

경로의 구조:

```
batch(curl) ──[HTTPS: TLS 핸드셰이크는 여기까지]── nginx ──[내부: 평문 HTTP]── admin WAS
```

## Solution — 단계별 명령어와 각 단계가 증명하는 범위

```bash
# 1) TCP 포트 도달 (방화벽 1차 확인 — 막히면 timeout)
nc -zv <host> <port>

# 2) TLS 핸드셰이크 + 인증서 (TLS 종단 = nginx까지 도달 확인)
openssl s_client -connect <host>:<port> -servername <host> </dev/null

# 3) HTTP 응답 (빈 바디 POST → 400이어도 응답 헤더가 핵심)
curl -v -X POST "https://<host>:<port>/<path>" -H "Content-Type: application/json" -d '{}'
# -v 출력에서 볼 것:
#   * SSL connection using TLSv1.3 ...  ← TLS 성공
#   < HTTP/1.1 400                       ← HTTP 응답 수신
#   < Set-Cookie: JSESSIONID=....app01   ← WAS 도달 증거
```

각 단계는 다음 단계를 보장하지 않는다:

| 단계 | 성공이 증명하는 것 | 실패 시 의심 구간 |
| --- | --- | --- |
| TCP 연결 | 방화벽·라우팅 통과, 포트에 리스너 존재 | 방화벽 미허용, 라우팅, 서비스 다운 |
| TLS 핸드셰이크 | **인증서를 가진 종단**(여기선 nginx)까지 도달 | TLS 설정, 포트에 다른 서비스 |
| HTTP 응답 | 그 종단이 HTTP를 처리함 | 502/504면 nginx 뒤 WAS 문제, 무응답이면 hang |
| WAS 도달 | 요청이 프록시를 **지나** 애플리케이션까지 감 | 프록시 라우팅 설정 |

## Why — 400 하나로는 "WAS 도달"을 증명할 수 없다

- 400은 nginx 자신도 만들 수 있는 상태코드다. 그래서 마지막 판정은 `Set-Cookie: JSESSIONID=<값>.<인스턴스명>`으로 했다 — 세션 쿠키는 서블릿 컨테이너(WAS)가 발급하고, 값 뒤의 접미사는 WildFly의 인스턴스 식별자(jvmRoute)라서 "어느 WAS 인스턴스가 응답했는지"까지 알려준다. 접미사가 대상 모듈의 인스턴스명이면 프록시를 지나 목적지 WAS까지 왕복했다는 증거가 된다.
- "TLS 핸드셰이크 성공 = HTTP 응답 보장"도 아니다. 핸드셰이크는 인증서를 가진 종단(TLS termination 지점)까지만 증명하며, 그 뒤 구간이 죽어 있으면 502/504가 오거나(그래도 HTTP 응답은 있음) 응답 없이 끊기거나 타임아웃까지 침묵할 수 있다. 구성에 따라 L4가 TLS를 통과(passthrough)시켜 WAS가 직접 핸드셰이크하는 경우도 있으므로, **인증서를 누가 들고 있는지**가 핸드셰이크의 증명 범위를 결정한다.

교훈: 도달성 확인은 "된다/안 된다"가 아니라 "어느 계층까지 도달했는가"로 답해야 한다. 단계별 명령어를 순서대로 수행하면 실패 지점이 곧 문제 구간이고, 성공 증적도 계층별로 남아 방화벽 작업을 요청받은 쪽과의 커뮤니케이션이 정확해진다.

## References

- [OpenSSL s_client 문서](https://docs.openssl.org/master/man1/openssl-s_client/)
- [curl — Verbose output](https://everything.curl.dev/usingcurl/verbose/index.html)
