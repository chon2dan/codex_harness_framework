# Session Handoff

## Goal
- 이 저장소를 Codex 앱용 프로젝트 하네스로 유지하고 개선한다.

## Current State
- Antigravity 전용 구조를 Codex 앱 중심 구조로 전환했다.
- 기본 작업 규칙은 `AGENTS.md`에 있다.
- 로컬 프리셋은 `.codex/project-skills/plan-start.md`와 `.codex/project-skills/coding-start.md`에 있다.
- 계획, 작업 보드, 회고, 세션 인계 문서는 `.codex/artifacts/`에 실제 파일로 남긴다.
- 사용자 원본 요구사항은 `requirements/input.txt`에 있으며, 명시 요청 없이는 수정하지 않는다.

## Read First
- `AGENTS.md`
- `.codex/project-skills/plan-start.md`
- `.codex/project-skills/coding-start.md`
- `requirements/input.txt`

## Important Decisions
- 전역 Codex 스킬 대신 프로젝트 로컬 프리셋 문서를 사용한다.
- `plan start`는 기획과 구현 계획 작성에 사용한다.
- `coding start`는 구현, 검증, 회고 작성에 사용한다.
- Codex 내부 상태에 의존하지 않고 중요한 작업 상태는 파일로 남긴다.

## Next Suggested Actions
- 새 세션에서는 먼저 `AGENTS.md`와 이 파일을 읽는다.
- 기획 작업이면 `plan start`라고 요청한다.
- 구현 작업이면 `coding start`라고 요청한다.
- 큰 결정이 바뀌면 이 파일을 갱신한다.

## Notes
- 안정적인 프로젝트 규칙은 `AGENTS.md`에 둔다.
- 일시적인 작업 상태와 다음 행동은 이 파일에 둔다.
