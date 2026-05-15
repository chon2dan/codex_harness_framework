# Codex App Harness

Codex 앱에서 새 프로젝트를 시작할 때 바로 복제해서 쓸 수 있는 최소 하네스입니다. 안티그래비티 전용 문구와 설정을 걷어내고, Codex의 실제 작업 흐름에 맞는 문서 구조와 운영 규칙만 남겼습니다.

## 포함된 것
- `AGENTS.md`: Codex가 따라갈 메인 운영 지침
- `.agents/templates/`: PRD, 아키텍처, ADR, UI 가이드 템플릿
- `.codex/project-skills/`: `plan start`, `coding start` 로컬 명령 프리셋
- `.codex/settings.json`: 하네스 메타데이터와 권장 검증 정책
- `.codex/artifacts/`: 계획, 작업 보드, 작업 회고를 남기는 실제 파일
- `requirements/input.txt`: 원본 요구사항 입력 파일

## 추천 사용 순서
1. `requirements/input.txt`에 사용자의 원문 요구사항을 넣는다.
2. 대화에서 `plan start`라고 말하고 `.codex/project-skills/plan-start.md` 기준으로 기획 문서와 `.codex/artifacts/implementation-plan.md`를 만든다.
3. 계획이 승인되면 `coding start`라고 말하고 `.codex/project-skills/coding-start.md` 기준으로 `.codex/artifacts/task-board.md`를 갱신하며 구현한다.
4. 작업이 끝나면 `.codex/artifacts/walkthrough.md`와 `docs/README.md`를 정리한다.

## 자주 쓰는 프롬프트
```text
AGENTS.md와 .codex/artifacts/session-handoff.md를 읽고 현재 상태를 파악해줘.
```

```text
plan start로 진행해줘. requirements/input.txt 원문은 수정하지 마.
```

```text
coding start로 진행해줘. 구현 후 가능한 검증까지 하고 walkthrough를 갱신해줘.
```

## 기본 산출물 예시
- `docs/requirement.md`
- `docs/PRD.md`
- `docs/ARCHITECTURE.md`
- `docs/ADR.md`
- `docs/UI_GUIDE.md`
- `.codex/artifacts/implementation-plan.md`
- `.codex/artifacts/task-board.md`
- `.codex/artifacts/walkthrough.md`

## 기본 구조
```text
.
├── AGENTS.md
├── README.md
├── .agents/templates/
├── .codex/project-skills/
├── .codex/artifacts/
├── .codex/settings.json
└── requirements/input.txt
```

## 메모
- `.codex/settings.json`은 하네스 메타데이터 파일이다. 프로젝트마다 검증 명령과 문서 경로를 조정해서 쓰면 된다.
- 실제 테스트 명령은 각 프로젝트에 존재하는 스크립트 기준으로 바꾸는 것이 맞다.
- Codex는 Antigravity처럼 내부 워크플로 산출물을 자동 파일로 만들어주지 않는다. 지속성이 필요한 계획과 작업 관리는 실제 파일로 남기는 편이 낫다.
- `.codex/project-skills/`는 자동 등록 스킬이 아니라 프로젝트 로컬 프리셋 문서다. 대화에서 이름을 말해주면 그 문서를 기준으로 작업하면 된다.
