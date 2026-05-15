# Codex App Harness

어디서든 pull 받아 `requirements/input.txt`에 요구사항만 넣고 Codex에게 `start`라고 말하면, 기획부터 구현과 검증까지 이어가도록 만든 프로젝트 하네스입니다.

## Quick Start
1. 이 저장소를 새 프로젝트로 복제합니다.
2. `requirements/input.txt`에 만들고 싶은 제품이나 기능 요구사항을 그대로 붙여 넣습니다.
3. Codex 앱에서 프로젝트를 열고 아래처럼 요청합니다.

```text
start
```

필요하면 더 명확하게 이렇게 말해도 됩니다.

```text
AGENTS.md를 읽고 start로 진행해줘. requirements/input.txt 원문은 보존해줘.
```

## 로컬 명령
- `start`: 요구사항에서 기획, 구현, 검증, 회고까지 이어가는 기본 명령
- `plan start`: 기획 문서와 구현 계획까지만 만드는 명령
- `coding start`: 승인된 계획을 기준으로 구현과 검증을 진행하는 명령
- `session handoff`: 새 세션이나 계정 전환을 위한 인계 문서 갱신 명령

## 구조
```text
.
├── AGENTS.md
├── README.md
├── requirements/input.txt
└── .codex
    ├── project-skills/
    ├── templates/
    ├── artifacts/
    └── settings.json
```

## 핵심 파일
- `AGENTS.md`: Codex가 따라야 할 상시 작업 규칙
- `.codex/project-skills/start.md`: 기본 end-to-end 실행 프리셋
- `.codex/project-skills/plan-start.md`: 기획 전용 프리셋
- `.codex/project-skills/coding-start.md`: 구현 전용 프리셋
- `.codex/templates/`: 선택적으로 사용할 문서 템플릿
- `.codex/artifacts/`: Codex가 작업 중 갱신하는 실제 상태 파일

## 사용 흐름
1. `start`가 요구사항을 읽고 필요한 문서만 생성합니다.
2. 구현 전에 `.codex/artifacts/implementation-plan.md`와 `.codex/artifacts/task-board.md`를 정리합니다.
3. 구현 가능한 범위는 바로 코드로 반영합니다.
4. 가능한 테스트, 빌드, 린트를 실행합니다.
5. 결과와 남은 리스크를 `.codex/artifacts/walkthrough.md`에 남깁니다.

## 주의
- `requirements/input.txt`는 입력 원문 보관 파일입니다. Codex에게도 원문 보존을 기본 규칙으로 지시합니다.
- 이 하네스는 Codex 앱의 `/명령어`를 등록하는 시스템이 아니라, 프로젝트 안에 둔 로컬 실행 프리셋입니다.
- 자동 검증 명령은 대상 프로젝트에 실제로 존재할 때만 실행합니다.
