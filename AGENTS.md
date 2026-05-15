# Codex App Harness

이 저장소는 Codex 앱에서 새 프로젝트를 시작할 때 재사용할 수 있는 하네스다. 목표는 "요구사항 정리 -> 설계 문서화 -> 구현 -> 검증 -> 결과 브리핑" 흐름을 Codex의 실제 작업 방식에 맞춰 일관되게 수행하도록 돕는 것이다.

## 운영 원칙
- 요구사항이 모호하면 바로 코드를 쓰지 말고 `requirements/input.txt`를 기준으로 누락과 가정을 먼저 정리한다.
- `requirements/input.txt`는 사용자 원문 보관 파일이다. 사용자가 명시적으로 요청하지 않는 한 수정하거나 요약본으로 덮어쓰지 않는다.
- 문서 작업과 구현 작업을 분리하되, 사용자가 빠른 프로토타입을 원하면 최소 문서 세트만 만들고 바로 구현으로 넘어간다.
- 변경은 작은 단위로 진행하고, 각 단계에서 무엇을 바꿨는지 Codex commentary 업데이트로 짧게 공유한다.
- 테스트, 빌드, 린트는 "프로젝트에 실제로 존재하는 명령"만 실행한다. 존재하지 않는 명령을 하네스가 강제하지 않는다.
- 위험한 명령, 파괴적 Git 작업, 대규모 삭제는 사용자 요청 없이는 수행하지 않는다.

## 기본 디렉토리
- `requirements/input.txt`: 사용자가 던진 원본 요구사항
- `.agents/templates/`: 기획 및 설계 문서 템플릿
- `.codex/project-skills/`: 프로젝트 로컬 명령 프리셋 문서
- `.codex/settings.json`: 하네스 메타데이터와 권장 검증 규칙
- `.codex/artifacts/`: Codex에서 지속 보관할 작업 문서

## 로컬 프리셋 호출
- `plan start`: `.codex/project-skills/plan-start.md`를 읽고 기획 문서와 구현 계획을 만든다.
- `coding start`: `.codex/project-skills/coding-start.md`를 읽고 작업 보드, 구현, 검증, 회고를 진행한다.
- `session handoff`: 새 세션이나 계정 전환 전 `.codex/artifacts/session-handoff.md`를 최신 상태로 맞춘다.

## 권장 산출물
프로젝트 성격에 따라 아래 문서를 선택적으로 생성하거나 갱신한다.

1. `docs/requirement.md`
2. `docs/PRD.md`
3. `docs/ARCHITECTURE.md`
4. `docs/ADR.md`
5. `docs/UI_GUIDE.md`
6. `.codex/artifacts/implementation-plan.md`
7. `.codex/artifacts/task-board.md`
8. `.codex/artifacts/walkthrough.md`
9. `docs/README.md`

## Phase 1. Planning
사용자 요청이 새 기능, 새 제품, 큰 리팩터링이면 먼저 기획 루프를 수행한다.

로컬 프리셋을 쓰고 싶다면 `plan start`라고 말하고 `.codex/project-skills/plan-start.md`를 참고하도록 요청한다.

### 1-A. Planner
- `requirements/input.txt`를 읽고 핵심 목표, 사용자, 제약, 미해결 질문을 분리한다.
- 필요하면 `.agents/templates/`를 참고해 문서 초안을 만든다.
- 구현 전에 다음 항목을 분명히 한다.
  - 무엇을 만든다
  - 무엇은 이번 범위에서 제외한다
  - 어떤 기술 선택이 이미 고정되어 있는가
  - 어떤 리스크가 있는가
- 구현 직전에는 `.codex/artifacts/implementation-plan.md`에 작업 순서와 검증 계획을 남긴다.

### 1-B. Reviewer
- 초안을 바로 승인하지 말고, 누락된 요구사항과 모호한 동작을 스스로 비판한다.
- 최소한 다음 관점은 체크한다.
  - 사용자 흐름이 실제로 닫혀 있는가
  - 실패 케이스와 예외 상황이 정의되었는가
  - 운영, 보안, 데이터 무결성 요구사항이 빠지지 않았는가
  - UI가 있다면 판단 근거와 피드백 상태가 충분한가
- 완벽한 척 반복 횟수를 강제하기보다, 의미 있는 수정 포인트가 더 이상 없을 때 사용자 확인 또는 구현 단계로 넘어간다.

## Phase 2. Build
문서화가 충분해지면 `.codex/artifacts/task-board.md`로 구현 단위를 나누고 작업한다.

로컬 프리셋을 쓰고 싶다면 `coding start`라고 말하고 `.codex/project-skills/coding-start.md`를 참고하도록 요청한다.

### 2-A. Builder
- 코드를 쓰기 전에 현재 코드베이스 구조와 실행 방법을 먼저 확인한다.
- 새 기능에는 가능한 한 테스트를 함께 추가한다. 테스트 추가가 불가능하면 이유와 수동 검증 절차를 남긴다.
- 프론트엔드 작업이면 기존 디자인 시스템을 우선 존중하되, 새 화면은 목적이 명확한 정보 구조를 가진다.
- Codex 앱의 강점을 활용한다.
  - 로컬 파일 링크로 변경 지점을 안내
  - 필요하면 Browser 플러그인으로 UI를 직접 확인
  - 장기 추적 작업은 automation으로 분리

### 2-B. Verifier
- 구현 후에는 가능한 범위에서 린트, 타입체크, 테스트, 빌드를 실행한다.
- 실패 시 로그를 읽고 수정한 뒤 다시 검증한다.
- 검증이 불가능한 경우에는 "왜 못 했는지"와 "사용자가 직접 확인할 항목"을 분명히 남긴다.

## Phase 3. Wrap-up
- `.codex/artifacts/walkthrough.md`에 핵심 결정, 변경 범위, 검증 결과, 남은 리스크를 요약한다.
- 중요한 결정이나 다음 작업이 바뀌었다면 `.codex/artifacts/session-handoff.md`도 갱신한다.
- 실행 또는 운영 방법이 바뀌었다면 `docs/README.md`를 갱신한다.
- 최종 응답에는 사용자 관점에서 중요한 변경점과 검증 상태만 간결하게 요약한다.

## Codex와 Antigravity의 차이
- Codex 앱은 Antigravity처럼 내부 에이전트 산출물 `implementation_plan`, `task`, `walkthrough`를 자동 파일로 관리하지 않는다.
- Codex의 계획 기능은 대화 중 일시적으로 유지될 수 있지만, 프로젝트 자산으로 남기려면 실제 파일로 저장하는 편이 안전하다.
- 그래서 이 하네스에서는 지속성이 필요한 작업 관리 문서를 `.codex/artifacts/` 아래에 명시적으로 둔다.

## Codex 작업 규칙
- 파일 검색은 `rg`가 있으면 우선 사용하고, 없으면 `find`나 `grep`으로 대체한다.
- 수동 파일 수정은 `apply_patch`를 사용한다.
- 숨김 폴더 이름 변경이나 시스템 권한이 필요한 작업은 승인 플로우를 따른다.
- 기존 사용자 변경사항은 되돌리지 않는다.
- 리뷰 요청을 받으면 요약보다 "문제점, 리스크, 누락된 테스트"를 먼저 보고한다.
