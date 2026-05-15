# start

이 문서는 pull 받은 프로젝트에서 `requirements/input.txt`만 채운 뒤 기획부터 구현과 검증까지 이어가기 위한 기본 프리셋이다.

## 호출 문구
- `start`
- `start로 진행해줘`
- `requirements/input.txt 읽고 기획부터 구현까지 진행해줘`

## 입력
- `AGENTS.md`
- `requirements/input.txt`
- `.codex/settings.json`
- 필요 시 `.codex/templates/`
- 기존 코드, 설정, 패키지 매니페스트, 문서

## 실행 순서
1. `requirements/input.txt`가 비어 있거나 placeholder만 있으면 사용자에게 요구사항 입력을 요청하고 멈춘다.
2. 저장소 구조와 기술 스택을 확인한다.
3. 요구사항을 목표, 범위, 제약, 위험, 불확실한 가정으로 나눈다.
4. 필요한 문서만 `docs/` 아래에 생성하거나 갱신한다.
5. `.codex/artifacts/implementation-plan.md`에 구현 순서와 검증 계획을 작성한다.
6. `.codex/artifacts/task-board.md`에 실행 가능한 작업 단위를 만든다.
7. 되돌리기 어려운 작업이 아니라면 구현을 진행한다.
8. 저장소에 존재하는 검증 명령만 실행한다.
9. `.codex/artifacts/walkthrough.md`에 변경 내용, 검증 결과, 남은 리스크를 남긴다.
10. 이어서 작업해야 할 내용이 있으면 `.codex/artifacts/session-handoff.md`를 갱신한다.

## 중단하고 확인해야 하는 경우
- 요구사항이 비어 있거나 placeholder뿐인 경우
- 실제 비용, 결제, 거래, 배포, 계정 변경, 데이터 삭제가 포함되는 경우
- 기술 선택이 여러 갈래이고 선택에 따라 구현 비용이 크게 달라지는 경우
- 외부 비밀값이나 권한이 필요해 사용자가 직접 준비해야 하는 경우

## 완료 기준
- 구현 가능한 범위가 코드나 문서에 반영되어 있다.
- 작업 보드와 walkthrough가 현재 상태를 설명한다.
- 실행한 검증과 실행하지 못한 검증이 구분되어 있다.
- 다음 세션에서 이어갈 정보가 session handoff에 남아 있다.
