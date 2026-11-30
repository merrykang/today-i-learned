# jsoup 새니타이저가 이미지 src만 조용히 지운 이유 — baseUri 함정

- 증상: 업로드한 이미지가 저장 후 사라짐. DB를 보니 **태그·style은 남고 src 속성만 제거** — 에러도 로그도 없음
- 원인: `preserveRelativeLinks(true)`는 상대 경로를 절대화하지 않고 보존할 뿐, 프로토콜 검사를 면제하지 않음. baseUri 없이 `Jsoup.clean(html, safelist)`로 호출하면 상대 URL 절대화 실패 → 검사 불가 → 속성 제거
- 해결: `Jsoup.clean(html, BASE_URI, safelist, ...)`로 사이트 기준 baseUri 명시
- 범인 확정은 **DB에 저장된 실제 값**을 본 순간 — 중간 산출물을 직접 봐야 어느 단계 문제인지 갈린다

교훈: 옵션 이름(preserve...)만 믿지 말고 검사 파이프라인을 이해할 것. "조용히 일부만 사라지는" 증상은 예외가 아니라 필터의 정상 동작인 경우가 많다.
