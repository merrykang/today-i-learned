# ML-KEM-768 하이브리드 결과 암호화 ② — SDK의 decapsulation, 태그 검증, 키 재료 zeroize

> 앞 편: [서버의 encapsulation과 KDF](2026-12-10-ml-kem-768-shake256-aes-gcm-server-encryption_1.md)

## Problem / Situation

서버가 `Base64(CT) + "|" + Base64(ciphertext‖tag)` 형태로 내려주는 암호화 결과를,
이용기관에 배포하는 클라이언트 SDK가 복호화해야 한다. 서버와 SDK는 서로 다른 JCA provider를
쓸 수 있는 환경(서버: 검증필 상용 모듈, SDK: 표준 JCE 조합 가능)이라 상호운용성도 검증 대상이었다.

## Solution — SDK(복호화) 측 흐름

```txt
① "|" 분리 → 각각 Base64 decode
② CT 길이 == 1088B 선검증 (아니면 즉시 형식 오류)
③ ML-KEM 개인키로 decapsulate → SS(32B) 복원
④ 서버와 동일한 KDF: SHAKE-256(SS) 64B → key(32B) / nonce(12B)
⑤ AES-256-GCM 복호화 — 태그 검증 실패 시 "변조 또는 키 불일치" 오류
⑥ finally 에서 ss / okm / key 등 키 재료 byte[] zeroize
```

```java
byte[] ss = null, okm = null, key = null;
try {
    // ③ decapsulation — CT에서 서버와 동일한 SS를 복원
    KeyGenerator kg = KeyGenerator.getInstance("ML-KEM", provider);
    kg.init(new KEMExtractSpec(clientPrivateKey, ct, "SharedSecret"), random);
    ss = kg.generateKey().getEncoded();

    okm = MessageDigest.getInstance("SHAKE256", provider).digest(ss);
    key = Arrays.copyOfRange(okm, 0, 32);
    byte[] nonce = Arrays.copyOfRange(okm, 32, 44);

    Cipher c = Cipher.getInstance("AES/GCM/NoPadding");
    c.init(Cipher.DECRYPT_MODE, new SecretKeySpec(key, "AES"),
           new GCMParameterSpec(128, nonce));
    return c.doFinal(ciphertextWithTag);   // 태그 불일치 → AEADBadTagException
} finally {
    for (byte[] b : new byte[][]{ss, okm, key}) {
        if (b != null) Arrays.fill(b, (byte) 0);   // ⑥ zeroize
    }
}
```

## Why

- **CT 길이 선검증**: ML-KEM-768 암호문은 1088B 고정(FIPS 203)이다. decap 전에 길이만 보고
  "형식 오류"와 "복호화 실패"를 구분해 주면, 연동 단계에서 Base64 이중 인코딩·필드 뒤바뀜 같은
  흔한 실수를 빠르고 정확한 메시지로 걸러낼 수 있다.
- **태그 실패는 하나의 오류로**: GCM 태그 불일치는 전송 중 변조일 수도, 키 불일치(잘못된 키파일)일 수도 있다.
  암호학적으로 둘을 구분할 수 없으므로 SDK는 "복호화 실패" 하나로 처리하고, 원인 분류는 운영 로그(어느 키로
  시도했는지)에 맡기는 게 맞다.
- **zeroize의 의미와 한계**: 공유비밀·유도키가 힙에 오래 남을수록 힙 덤프·스왑에 노출될 창이 커진다.
  `byte[]`를 쓰고 finally에서 0으로 덮는 것이 할 수 있는 최선이고, `String`에 담는 순간 불변 객체라
  지울 방법이 없어진다. (GC 복사·JIT 최적화 때문에 완전 보장은 아니라는 한계도 알고 쓸 것)

## 개념 조사 — 서로 다른 JCA provider 간 상호운용성

- 암호문은 표준(FIPS 203, SP 800-38D)을 따르는 한 provider가 달라도 호환된다. 깨지는 지점은 보통
  **알고리즘 문자열과 파라미터 해석 차이**다: `"SHAKE256"`(하이픈 유무), digest 기본 출력 길이(64B인지),
  GCM 태그 길이 지정(비트 단위 128) 같은 것들을 양쪽에서 명시적으로 고정해야 한다.
- 저장된 공개키 복원은 `KeyFactory.getInstance("ML-KEM-768", provider)` + `X509EncodedKeySpec` 조합인데,
  provider마다 `ML-KEM` / `ML-KEM-768` / `MLKEM768` 등 **별칭 등록이 다르다**. provider jar의 서비스 등록
  목록을 확인하고, 안 되면 provider 벤더 문서를 봐야 한다 — 이름 추측으로 돌리면 `NoSuchAlgorithmException`의
  원인을 한참 헤맨다.
- 상호운용 테스트는 "서버 provider로 encap → SDK provider로 decap"의 **교차 왕복 테스트**로 자동화해 두는 것이
  가장 확실하다. SS 일치 → KDF 출력 일치 → 평문 일치 순으로 비교하면 깨진 단계가 바로 드러난다.

## References

- [FIPS 203 — ML-KEM (암호문·키 길이 표)](https://csrc.nist.gov/pubs/fips/203/final)
- [RFC 8017 / JCA 문서 — Java Cryptography Architecture Reference Guide](https://docs.oracle.com/en/java/javase/17/security/java-cryptography-architecture-jca-reference-guide.html)
