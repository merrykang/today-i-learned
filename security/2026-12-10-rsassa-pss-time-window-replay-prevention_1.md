# 서버 간 API 인증 패턴 — RSASSA-PSS 서명 + 요청시각 시간 윈도우로 재전송 방지

## Problem / Situation

내부의 다른 존(zone)에 있는 관리 서버의 통계 조회 API를 배치 서버가 호출해야 했다.
네트워크 방화벽과 별개로 애플리케이션 레벨에서 두 가지가 필요했다:
① 호출자가 정말 우리 배치인지(인증), ② 캡처된 요청을 나중에 다시 쏘는 재전송(replay)을 막는 것.

## Solution

**클라이언트(배치) — 매 호출마다 시각을 서명에 바인딩:**

```java
// request_date 는 "매 호출 시점"에 생성 — 미리 만들어 두면 윈도우 검증에 걸린다
String requestDate = new SimpleDateFormat("yyyyMMddHHmmss").format(new Date());

Signature sig = Signature.getInstance("RSASSA-PSS");   // Java 11+
sig.setParameter(new PSSParameterSpec("SHA-256", "MGF1",
        MGF1ParameterSpec.SHA256, 32, 1));
sig.initSign(privateKey);                              // PKCS#8 PEM, 기동 시 1회 로드
sig.update((PRODUCT_CODE + "|" + requestDate).getBytes(StandardCharsets.UTF_8));
String signature = Base64.getEncoder().encodeToString(sig.sign());
// 요청 JSON 에 request_date 와 signature 를 함께 싣는다
```

**서버 — 두 단계 검증:**

1. `request_date`가 서버 시각 기준 **±5분 윈도우** 안인지 검사 (벗어나면 즉시 거절)
2. 등록된 공개키로 `고정문자열|request_date` 서명 검증

서명 대상에 `request_date`가 들어 있으므로, 공격자가 시각만 바꿔치기하면 서명이 깨지고,
서명째 재전송하면 윈도우에 걸린다.

## Why

- **서명만으로는 재전송을 못 막는다.** 서명은 "이 메시지를 키 소유자가 만들었다"만 보장한다.
  캡처한 요청 전체를 그대로 다시 보내면 서명도 그대로 유효하다. 그래서 **한 번만 유효한 값**
  (여기선 시각)을 서명 안에 묶어야 한다.
- **윈도우 크기의 트레이드오프**: 좁히면 서버 간 시계 오차(NTP 드리프트)로 정상 요청이 거절되고,
  넓히면 재전송 가능 창이 커진다. 5분은 내부 서버 간(NTP 동기화 전제)에서 흔한 절충값.
- **남는 한계**: 윈도우 "안"에서의 재전송은 이 구조로 못 막는다. 조회성(멱등) API라 수용했지만,
  상태를 바꾸는 API라면 nonce를 서버에 저장해 1회성까지 보장하는 단계가 다음이다.
- **운영 디테일**: 개인키는 기동 시 1회 로드(매 호출 디스크 읽기 불필요), `request_date`는 호출
  직전에 생성(배치 큐에서 대기하다 5분 넘기면 실패) — 이 두 가지의 "시점"이 반대라는 게 포인트.

## 개념 조사 — RSASSA-PSS vs PKCS#1 v1.5

둘 다 RSA 서명 스킴(RFC 8017)이지만:

- **PKCS#1 v1.5 서명**: 결정적(같은 입력 → 같은 서명). 패딩이 고정 구조라 역사적으로 구현 취약점
  (패딩 검증 허술로 인한 위조)이 여러 번 나왔다. 레거시 호환용.
- **RSASSA-PSS**: 랜덤 솔트가 들어가 확률적(같은 입력도 매번 다른 서명). 보안성이 RSA 가정으로
  환원되는 증명이 있어 신규 설계의 권장 스킴. 파라미터(해시, MGF1 해시, 솔트 길이)를 양쪽이
  똑같이 맞춰야 검증이 성립한다 — 위 코드의 `PSSParameterSpec`이 그 고정.
- Java는 11부터 `Signature.getInstance("RSASSA-PSS")`를 기본 제공. Java 8이면 BouncyCastle 필요 —
  호출자와 검증자의 **JDK 버전부터 확인**하고 설계할 것.

## References

- [RFC 8017 — PKCS #1 v2.2 (RSASSA-PSS, RSASSA-PKCS1-v1_5)](https://www.rfc-editor.org/rfc/rfc8017)
- 관련 TIL: [RSA 키쌍은 "서버별"이 아니라 "신원별"로 만든다](2026-11-23-rsa-keypair-per-identity_1.md),
  [검증기가 복수 키를 받으면 키 교체가 무중단이 된다](2026-11-24-multi-key-verification-rotation_1.md)
