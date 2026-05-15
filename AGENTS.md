# Codex App Harness

이 저장소는 Codex 앱에서 새 프로젝트를 시작할 때 사용하는 재사용 하네스다. 목표는 저장소를 pull 받은 뒤 `requirements/input.txt`에 요구사항만 넣으면 Codex가 기획, 구현, 검증, 인계 문서까지 같은 방식으로 진행하도록 만드는 것이다.

## 기본 원칙
- 기본 진입점은 `start`다. 사용자가 `start`라고 말하면 `.codex/project-skills/start.md`를 읽고 기획부터 구현까지 이어간다.
- `requirements/input.txt`는 사용자 원문 입력 슬롯이다. 사용자가 명시하지 않는 한 요약본으로 덮어쓰거나 임의로 재작성하지 않는다.
- 문서는 필요한 것만 만든다. 모든 템플릿을 의무적으로 채우지 않는다.
- 구현은 저장소의 기존 구조와 기술 스택을 먼저 확인한 뒤 진행한다.
- 검증은 실제로 존재하는 명령만 실행한다. 없는 `lint`, `build`, `test` 스크립트를 만들어낸 것처럼 취급하지 않는다.
- 위험한 명령, 강제 push, 하드 reset, 대규모 삭제, 실제 결제/거래/배포 같은 되돌리기 어려운 행동은 사용자 확인 없이 수행하지 않는다.

## 디렉토리 역할
- `requirements/input.txt`: 사용자가 붙여 넣는 원본 요구사항
- `.codex/project-skills/`: 로컬 명령 프리셋
- `.codex/templates/`: 기획과 설계 문서 템플릿
- `.codex/artifacts/`: 계획, 작업 보드, 회고, 세션 인계 문서
- `.codex/settings.json`: 하네스 메타데이터

## 로컬 명령
- `start`: 요구사항 분석, 필요한 문서 생성, 구현 계획 작성, 구현, 검증, 회고까지 진행한다.
- `plan start`: 구현 전 기획과 구현 계획까지만 진행한다.
- `coding start`: 이미 승인된 계획을 기준으로 구현과 검증을 진행한다.
- `session handoff`: 새 세션이나 계정 전환 전에 현재 상태를 인계 문서로 정리한다.

## Start Workflow
1. `requirements/input.txt`와 이 파일을 먼저 읽는다.
2. 현재 저장소 구조, 패키지 매니페스트, 실행 스크립트, 기존 문서를 확인한다.
3. 요구사항에서 목표, 범위, 제약, 불확실한 가정, 위험한 작업 여부를 분리한다.
4. 필요한 문서만 `docs/` 아래에 만든다.
5. `.codex/artifacts/implementation-plan.md`와 `.codex/artifacts/task-board.md`를 갱신한다.
6. 구현 가능한 작업은 바로 구현한다.
7. 가능한 검증을 실행하고 결과를 `.codex/artifacts/walkthrough.md`에 남긴다.
8. 다음 세션에서 이어갈 정보가 있으면 `.codex/artifacts/session-handoff.md`를 갱신한다.

## 권장 산출물
- `docs/requirement.md`
- `docs/PRD.md`
- `docs/ARCHITECTURE.md`
- `docs/ADR.md`
- `docs/UI_GUIDE.md`
- `docs/README.md`
- `.codex/artifacts/implementation-plan.md`
- `.codex/artifacts/task-board.md`
- `.codex/artifacts/walkthrough.md`
- `.codex/artifacts/session-handoff.md`

## 작업 규칙
- 파일 검색은 `rg`가 있으면 우선 사용하고, 없으면 `find`나 `grep`으로 대체한다.
- 수동 파일 수정은 `apply_patch`를 사용한다.
- 기존 사용자 변경사항은 되돌리지 않는다.
- 작업 중 새로 발견한 위험이나 범위 변경은 숨기지 않고 사용자에게 알린다.
- 리뷰 요청을 받으면 요약보다 문제점, 리스크, 누락된 테스트를 먼저 보고한다.
