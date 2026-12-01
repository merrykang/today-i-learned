# HMAC 응답 검증은 "재직렬화한 JSON"이 아니라 "원문 바이트"로 해야 한다

## Problem / Situation

서버 간 API 응답에 무결성 검증용 HMAC 서명이 붙어 있었다. 서명 대상은 응답 JSON의 `results` 배열이고, 서버 쪽은 자신이 직렬화한 문자열에 대해 `HmacSHA256`을 계산해 `signature` 필드로 내려준다.

클라이언트에서 처음 떠올린 검증 방법은 "응답을 파싱한 뒤 `results`를 다시 JSON으로 직렬화해서 HMAC을 계산"하는 것이었다. 그런데 이 방식은 서버와 클라이언트의 JSON 라이브러리가 다르면(서버 gson, 클라이언트 jackson) 깨진다.

## Why — JSON 직렬화는 바이트 단위로 동일하지 않다

HMAC은 입력 바이트가 1비트만 달라도 결과가 완전히 달라진다. 그런데 JSON 직렬화 결과는 라이브러리·설정에 따라 달라질 수 있는 것투성이다:

- 키 순서 (JSON 스펙상 순서는 의미가 없지만 바이트로는 다름)
- 공백·개행 유무
- 숫자 표현 (`1` vs `1.0`, 지수 표기)
- 유니코드 이스케이프 (`한` vs `한`)
- null 필드 포함 여부

즉 "파싱 → 재직렬화"를 거치면 의미상 같은 JSON이라도 서버가 서명한 바이트와 달라질 수 있고, 검증은 간헐적·환경 의존적으로 실패한다. 이런 버그는 로컬에서 되다가 특정 데이터에서만 깨지는 식이라 추적이 어렵다.

## Solution — 응답 문자열에서 서명 대상 원문을 그대로 잘라낸다

파싱 결과가 아니라 **수신한 응답 문자열 자체**에서 `results` 배열 구간을 추출해 그 바이트로 HMAC을 계산했다. 단순 `indexOf('[')`/`lastIndexOf(']')`로는 배열 안 문자열에 `[`, `]`가 들어 있을 때 깨지므로, 문자열 리터럴과 이스케이프를 인식하며 대괄호 깊이를 세는 최소 파서를 썼다:

```java
private String extractResultsRaw(String response) {
    int keyIdx = response.indexOf("\"results\":");
    if (keyIdx < 0) return null;
    int start = response.indexOf('[', keyIdx);
    if (start < 0) return null;
    int depth = 0;
    boolean inString = false, escaped = false;
    for (int i = start; i < response.length(); i++) {
        char c = response.charAt(i);
        if (escaped) { escaped = false; continue; }
        if (c == '\\') { escaped = inString; continue; }
        if (c == '"') { inString = !inString; continue; }
        if (inString) continue;
        if (c == '[') depth++;
        else if (c == ']' && --depth == 0) return response.substring(start, i + 1);
    }
    return null;
}
```

검증은 `hmac(extractResultsRaw(response)).equals(signature)` 한 줄로 끝난다. 재직렬화가 없으므로 라이브러리 차이의 영향이 원천적으로 사라진다.

## 표준은 이 문제를 어떻게 피하나

JWS(RFC 7515)가 서명 대상을 "JSON 객체"가 아니라 **base64url로 인코딩한 바이트열**로 고정하는 이유가 정확히 이것이다. 서명·검증 양쪽이 같은 바이트를 보도록 강제하면 직렬화 차이 문제가 아예 성립하지 않는다. JSON 자체에 정규화가 필요하면 JCS(RFC 8785, JSON Canonicalization Scheme) 같은 정규화 규칙을 양쪽이 합의해야 한다.

교훈: **서명/HMAC의 대상은 "데이터"가 아니라 "바이트"다.** 프로토콜을 설계할 입장이라면 서명 대상을 인코딩된 바이트열로 고정하는 게 맞고, 이미 있는 프로토콜을 따라가는 입장이라면 파싱 전에 원문을 확보해 그대로 검증해야 한다.

## References

- [RFC 7515 — JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515)
- [RFC 8785 — JSON Canonicalization Scheme (JCS)](https://www.rfc-editor.org/rfc/rfc8785)
