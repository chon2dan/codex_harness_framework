# plan start

이 문서는 코덱스에서 프로젝트 로컬 기획 프리셋처럼 사용한다.

## 언제 쓰나
- 새 프로젝트 기획
- 큰 기능 추가 전 요구사항 구조화
- 구현 전 문서 초안 정리

## 입력
- `requirements/input.txt`
- `AGENTS.md`
- 필요 시 `.agents/templates/` 아래 문서 템플릿

## 해야 할 일
1. 원본 요구사항에서 목표, 사용자, 제약, 미해결 가정을 분리한다.
2. 필요한 문서만 골라 `docs/` 아래 초안을 만든다.
3. 구현 순서, 리스크, 검증 계획을 `.codex/artifacts/implementation-plan.md`에 정리한다.
4. 작업 규모가 크면 다음 구현 단계를 `.codex/artifacts/task-board.md`에도 미리 쪼개 둔다.

## 산출물
- 필요 시 `docs/requirement.md`
- 필요 시 `docs/PRD.md`
- 필요 시 `docs/ARCHITECTURE.md`
- 필요 시 `docs/ADR.md`
- 필요 시 `docs/UI_GUIDE.md`
- `.codex/artifacts/implementation-plan.md`
- 선택적으로 `.codex/artifacts/task-board.md`

## 규칙
- `requirements/input.txt` 원문은 수정하지 않는다.
- 문서 수를 불리지 말고 필요한 것만 만든다.
- 가정, 리스크, 제외 범위를 문서에 분명히 남긴다.
