# 파이썬 스크립트: src/logging/task_tracer.py

이 스크립트는 에이전트가 특정 작업을 수행하는 동안의 실행 과정을 상세하고 구조화된 로그로 기록하는 `TaskTracer` 클래스를 정의합니다.

## 목적 및 기능

이 모듈의 주요 목적은 단순한 텍스트 로그를 넘어, 에이전트의 "생각"과 "행동"의 모든 단계를 포함하는 완전하고 기계가 읽을 수 있는 기록을 생성하는 것입니다. 이는 에이전트의 행동을 디버깅하고, 성능을 분석하며, 중단된 벤치마크 실행을 재개하는 데 매우 중요합니다. 이 로그 파일은 에이전트 작업의 "블랙박스"와 같은 역할을 합니다.

## 주요 구성 요소 및 메소드

### `TaskTracer` (Pydantic BaseModel)

이 스크립트의 핵심은 `pydantic.BaseModel`을 상속하는 `TaskTracer` 클래스입니다. Pydantic을 사용함으로써 데이터 유효성 검사, JSON으로의 쉬운 직렬화, 그리고 로그 데이터를 위한 명확하고 타입이 지정된 구조를 얻을 수 있습니다.

-   **구조화된 데이터 필드**: 클래스는 작업 실행의 전체 과정을 기록하기 위한 포괄적인 필드들을 가지고 있습니다.
    -   **작업 정보**: `task_id`, `task_name`, `ground_truth`, `input` 등.
    -   **시간 정보**: `start_time`, `end_time`.
    -   **최종 결과**: `final_boxed_answer`, `judge_result` (LLM 판정 결과), `error`.
    -   **실행 세부 정보**:
        -   `main_agent_message_history`: 메인 에이전트와 LLM 간의 전체 대화 기록.
        -   `sub_agent_message_history_sessions`: 각 하위 에이전트 세션별 전체 대화 기록을 저장하는 딕셔너리.
        -   `step_logs`: `StepRecord` 객체의 리스트로, "tool_call_start", "llm_call_success"와 같은 이벤트를 시간 순서대로 상세히 기록합니다.

### `StepRecord` 모델

-   작업 생명주기 내의 단일 이벤트나 단계를 나타내는 중첩된 Pydantic 모델입니다. 타임스탬프, 상태(info, warning, failed 등), 메시지 및 관련 메타데이터를 포함합니다.

### 주요 메소드

-   **`log_step(...)`**:
    -   `Orchestrator`와 같은 다른 시스템 구성 요소들이 `step_logs`에 새로운 이벤트를 추가하기 위해 사용하는 기본 메소드입니다. `StepRecord`를 생성하여 리스트에 추가합니다.

-   **`start_sub_agent_session(...)` / `end_sub_agent_session(...)`**:
    -   하위 에이전트 호출에 대한 로깅을 관리하는 메소드들입니다. 하위 에이전트의 대화 기록이 고유한 세션 ID 아래에 별도로 저장되도록 보장합니다.

-   **`save()`**:
    -   전체 `TaskTracer` 객체를 Pydantic의 `model_dump_json` 메소드를 사용하여 보기 좋게 포맷된 JSON 파일로 직렬화합니다.
    -   이 메소드는 (예: 모든 주요 단계 이후) 자주 호출되고, `finally` 블록에서 사용되도록 설계되었기 때문에, 메인 프로세스의 충돌을 방지하기 위해 자체 예외를 처리하는 등 견고하게 만들어졌습니다.
