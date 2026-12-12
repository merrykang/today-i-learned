# 첨부파일을 글보다 먼저 업로드하는 UX의 테이블 설계 — FK NULL 스테이징 + 고아 정리 배치

## Problem / Situation

게시판 에디터의 흔한 UX: 사용자는 **글을 저장하기 전에** 파일부터 올린다(본문 이미지 삽입 포함).
그런데 업로드 시점에는 글 번호(FK)가 아직 없다. FK를 NOT NULL로 잡으면 업로드 자체가 불가능하고,
업로드를 글 저장 뒤로 미루면 에디터 UX가 망가진다. 게다가 파일을 올려놓고 글을 끝내 저장하지 않는
사용자도 있다 — 이 파일들은 누가 치우나?

## Solution

**① 업로드 시: FK NULL 스테이징 행.**

```sql
INSERT INTO BOARD_FILE (BOARD_NO, ORG_NAME, SAVE_PATH, ...)
VALUES (NULL, :orgName, :savePath, ...);   -- 글 번호 없이 임시 적재
```

**② 글 저장 시: 화면이 보낸 첨부 ID 목록으로 연결.** 저장 요청에 `fileIds`를 실어 보내고,
그 목록의 행만 `BOARD_NO`를 채운다. 에디터에서 [제거]한 첨부는 DOM에서만 사라지고 목록에서
빠지므로, **목록에 없는 행 = 소프트 삭제** 처리. 즉 "제거"가 즉시 DELETE가 아니라 "연결 안 함"이다.

**③ 고아 행은 배치가 정리.** `BOARD_NO IS NULL`이고 등록된 지 유예 기간(예: 24h)이 지난 행과
그 실파일을 주기 배치로 삭제한다. 배치는 다중 노드에 배포되므로 ShedLock 분산락으로 1노드만 실행.

**④ 공개/비공개 디렉터리 분리.** 업로드 파일은 웹루트 **밖** 비공개 디렉터리에 저장하고(미게시 글의
첨부가 URL로 노출되면 안 되므로), 게시 시 공개 경로로 rename, 게시 중지 시 역방향 rename. 삭제가
아니라 이동이라 원본이 보존된다.

**⑤ 파일 작업과 DB 트랜잭션의 2레이어 보정.** 파일시스템은 트랜잭션에 참여하지 못하므로:
- 레이어1 — 다중 서버 중 일부만 성공하면 성공분을 즉시 되돌려 "반쪽 상태"를 남기지 않는다.
- 레이어2 — 파일 작업은 전부 성공했는데 DB 트랜잭션이 롤백되면, `afterCompletion(STATUS_ROLLED_BACK)`
  훅에 등록해 둔 보정 작업이 파일을 되돌린다.

## Why

- **왜 업로드 즉시 연결하지 않고 저장 시점에 연결하나**: 글 저장 전에는 연결할 대상이 없고,
  임시 글 행을 먼저 만드는 방식은 "빈 글" 고아를 또 만든다. 고아를 파일 쪽 한 군데로 모는 설계가 단순하다.
- **왜 [제거]를 즉시 DELETE하지 않나**: 사용자가 제거 후 저장을 취소하면 파일이 돌아와야 한다.
  저장 확정 전의 모든 상태 변화는 되돌릴 수 있어야 하므로, 확정(저장) 시점에 한 번에 반영한다.
- **왜 고아 정리가 배치인가**: 업로드 직후의 NULL 행은 "작성 중"과 "버려짐"을 구분할 수 없다.
  유예 기간을 둔 배치만이 안전하게 구분할 수 있고, 삭제 로직이 멱등(남은 것만 지움)이라 실패해도
  다음 주기가 이어받는다.

## ShedLock 메모

- `@SchedulerLock(name, lockAtMostFor, lockAtLeastFor)` — DB 락 테이블로 "여러 노드 중 하나만 실행"을 보장.
- `lockAtMostFor`는 **락 보유 노드가 죽었을 때 락이 풀리는 시한**이므로, 작업 최대 소요보다 길게.
- ShedLock이 있다는 것 자체가 "이 배치는 어느 노드에서 돌지 모른다"는 뜻 — 파일 삭제 배치라면
  모든 노드가 같은 저장소(또는 전 서버 각각)에 접근 가능해야 한다는 인프라 전제가 따라온다.

## References

- [ShedLock](https://github.com/lukas-krecan/ShedLock)
- [Spring TransactionSynchronization — afterCompletion](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/support/TransactionSynchronization.html)
