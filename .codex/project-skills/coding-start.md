# coding start

이 문서는 코덱스에서 프로젝트 로컬 구현 프리셋처럼 사용한다.

## 호출 문구
- `coding start`
- `coding start로 진행해줘`
- `implementation-plan 기준으로 구현 시작해줘`

## 언제 쓰나
- 기획 승인 후 구현 시작
- 진행 중 작업의 범위 재확인
- 구현, 검증, 회고까지 한 번에 정리할 때

## 입력
- `AGENTS.md`
- 관련 `docs/` 문서
- `.codex/artifacts/implementation-plan.md`
- `.codex/artifacts/task-board.md`

## 해야 할 일
1. 구현 범위를 문서와 계획 파일에서 다시 확인한다. 계획 파일이 placeholder 상태라면 먼저 `plan start` 흐름을 수행한다.
2. 진행할 작업을 `.codex/artifacts/task-board.md`의 ready, in progress, blocked, done 중 적절한 곳에 갱신한다.
3. 코드를 구현하고 필요한 테스트를 추가한다.
4. 저장소에 실제로 존재하는 검증 명령만 실행한다.
5. 변경 내용, 검증 결과, 남은 리스크를 `.codex/artifacts/walkthrough.md`에 정리한다.
6. 다음 세션에서 이어서 해야 할 일이 있으면 `.codex/artifacts/session-handoff.md`를 갱신한다.

## 산출물
- 코드 변경
- `.codex/artifacts/task-board.md`
- `.codex/artifacts/walkthrough.md`

## 규칙
- 없는 테스트 명령을 만들어 강제하지 않는다.
- 테스트를 못 붙이면 이유와 수동 검증 절차를 남긴다.
- 작업 보드는 짧고 구체적으로 쓴다.
- 사용자가 명시하지 않았다면 `requirements/input.txt`는 수정하지 않는다.

## 완료 기준
- 작업 보드가 현재 상태를 반영한다.
- 변경 내용과 검증 결과가 walkthrough에 남아 있다.
- 실패한 검증이나 남은 리스크가 숨겨지지 않았다.
