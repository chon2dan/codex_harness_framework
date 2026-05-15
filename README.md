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
2. 구현 전에 `Planner`, `Builder`, `Reviewer` 페르소나로 문서와 구현 계획을 반복검증합니다.
3. 반복검증 결과를 반영해 `.codex/artifacts/implementation-plan.md`와 `.codex/artifacts/task-board.md`를 정리합니다.
4. 구현 가능한 범위는 바로 코드로 반영합니다.
5. 주요 변경 뒤 구현 결과를 다시 반복검증합니다.
6. 가능한 테스트, 빌드, 린트를 실행합니다.
7. 결과, 반복검증 요약, 남은 리스크를 `.codex/artifacts/walkthrough.md`에 남깁니다.

## 반복검증
- 기본 페르소나는 `Planner`, `Builder`, `Reviewer`입니다.
- 기획 단계 기본 루프는 최소 5회, 최대 10회입니다. 5회차 이후 자체 만족 기준을 넘으면 종료하고, 넘지 못하면 최대 10회까지 재검토합니다.
- 10회차에도 자체 만족 기준을 넘지 못하면 10회차 결과를 사용하고 남은 리스크를 기록합니다.
- 자체 만족 기준은 요구사항 충족, 범위 명확성, 구현 가능성, 리스크 식별, 검증 가능성, 작업 분해 명확성입니다.
- 보안, UX, 성능, 데이터, 운영 리스크가 큰 작업은 추가 페르소나를 둡니다.
- 반복검증은 실제 테스트를 대체하지 않으며, 실행 가능한 검증 명령은 별도로 수행합니다.

## 주의
- `requirements/input.txt`는 입력 원문 보관 파일입니다. Codex에게도 원문 보존을 기본 규칙으로 지시합니다.
- 이 하네스는 Codex 앱의 `/명령어`를 등록하는 시스템이 아니라, 프로젝트 안에 둔 로컬 실행 프리셋입니다.
- 자동 검증 명령은 대상 프로젝트에 실제로 존재할 때만 실행합니다.
