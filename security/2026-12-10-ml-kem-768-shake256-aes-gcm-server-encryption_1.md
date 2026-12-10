# ML-KEM-768 하이브리드 결과 암호화 ① — 서버의 encapsulation과 KDF, RSA 단계가 통째로 사라진다

## Problem / Situation

본인확인 결과(개인정보 JSON)를 이용기관에 전달하는 기존 구조는 이랬다.

```txt
랜덤 Key/IV 생성 → 개인정보 JSON을 AES-256-CBC 암호화
→ Key/IV + SHA-256(JSON) 을 RSA-OAEP-2048 로 암호화해 함께 전달
```

여기에 양자내성암호(PQC) 버전을 신설하면서 **RSA 부분만 ML-KEM-768 KEM으로 교체**하는 과제를 받았다.
처음에는 "RSA 자리에 ML-KEM을 끼워 넣으면 되겠지"라고 생각했는데, KEM은 동작 방식 자체가 달라서
**랜덤 Key/IV 생성 단계와 RSA 암호화 단계가 통째로 사라지는** 구조 변경이었다.

## Solution — 서버(암호화) 측 흐름

```txt
① 이용기관 ML-KEM-768 공개키 로드
② encapsulate → 암호문 CT(1088B) + SharedSecret SS(32B) "동시에" 생성
③ SHAKE-256(SS) 로 64B digest → key = [0..32), nonce = [32..44)
④ 개인정보 JSON 을 AES-256-GCM(태그 128bit) 암호화
⑤ 응답 = Base64(CT) + "|" + Base64(ciphertext ‖ tag)
```

```java
// ② KEM encapsulation — 공유비밀과 그것을 운반할 암호문이 한 번에 나온다
KeyGenerator kg = KeyGenerator.getInstance("ML-KEM", provider);
kg.init(new KEMGenerateSpec(clientPublicKey, "SharedSecret"), random);
SecretKeyWithEncapsulation enc = (SecretKeyWithEncapsulation) kg.generateKey();
byte[] ct = enc.getEncapsulation();   // 1088B — 상대에게 보낼 것
byte[] ss = enc.getEncoded();         // 32B  — 나만 갖는 공유비밀

// ③ SHAKE-256 XOF 를 KDF 로 사용
MessageDigest md = MessageDigest.getInstance("SHAKE256", provider); // 64B 출력
byte[] okm = md.digest(ss);
byte[] key = Arrays.copyOfRange(okm, 0, 32);
byte[] nonce = Arrays.copyOfRange(okm, 32, 44); // GCM 권장 nonce 12B
```

## Why

- **KEM은 "내 키를 암호화해서 보내는" 것이 아니다.** RSA 방식은 내가 만든 Key/IV를 공개키로 감싸 보내지만,
  ML-KEM의 encapsulate는 상대 공개키를 넣으면 **CT와 SS가 동시에 생성**된다. 내가 비밀값을 고르는 단계가 없다.
  그래서 `generateRandomKeyIv()` 같은 코드가 이 경로에는 존재하지 않는다 — KDF가 그 역할을 대체한다.
- **별도 해시 검증이 사라진 이유**: 기존 CBC는 자체 무결성 보장이 없어 SHA-256 해시를 따로 실어 보냈다.
  GCM은 AEAD라 인증 태그가 암호화에 내장되므로, 복호화 성공 자체가 무결성 검증이다.
- **nonce를 난수가 아니라 KDF 출력에서 유도해도 되는 이유**: GCM의 금지 조건은 "같은 key로 같은 nonce 재사용"인데,
  이 구조는 거래마다 encapsulation을 새로 하므로 SS가 매번 달라지고, key/nonce 쌍이 통째로 1회용이 된다.

## 개념 조사

- **KEM-DEM 패턴**: 비대칭(KEM)으로 세션키를 합의하고 대칭(DEM, 여기선 AES-GCM)으로 본문을 암호화하는
  하이브리드 암호화의 표준 패턴. TLS 1.3 하이브리드 키교환, HPKE(RFC 9180)도 같은 골격이다.
- **FIPS 203 ML-KEM-768 파라미터**: 공개키 1184B / 암호문 1088B / 공유비밀 32B.
  수신 측에서 CT 길이 1088B 선검증이 가능한 근거가 이 고정 길이다.
- **SHAKE-256**: SHA-3 계열의 XOF(가변 길이 출력 함수). 해시와 달리 원하는 길이(여기선 64B)를 뽑을 수 있어
  "하나의 비밀에서 key+nonce를 한 번에 유도"하는 간단한 KDF로 쓸 수 있다.
- **JCA provider 등록**: 검증필 암호 모듈은 `Security.addProvider()`가 선행돼야 한다. Spring(war)은 main 진입점이
  없으므로 `@Configuration` + `@PostConstruct`에서 1회 등록한다. JVM 전역 상태라 프로세스당 한 번이면 된다.

## References

- [FIPS 203 — Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final)
- [NIST SP 800-38D — GCM 권고 (nonce 96bit 권장)](https://csrc.nist.gov/pubs/sp/800/38/d/final)
- [RFC 9180 — Hybrid Public Key Encryption (KEM-DEM 구조 참고)](https://www.rfc-editor.org/rfc/rfc9180)

> 다음 편: [SDK(복호화) 측 — decap, 태그 검증, 키 재료 zeroize](2026-12-10-ml-kem-768-shake256-aes-gcm-sdk-decryption_1.md)
