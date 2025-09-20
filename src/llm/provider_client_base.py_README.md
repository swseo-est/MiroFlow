# 파이썬 스크립트: src/llm/provider_client_base.py

이 스크립트는 모든 특정 언어 모델(LLM) 제공자 클라이언트의 기반이 되는 추상 기본 클래스(ABC)인 `LLMProviderClientBase`를 정의합니다.

## 목적 및 기능

이 기본 클래스의 주요 목적은 프레임워크의 모든 LLM 클라이언트가 준수해야 하는 표준 **인터페이스** 또는 **계약**을 설정하는 것입니다. 공통 속성 및 추상 메소드 집합을 정의함으로써, `Orchestrator`가 각 제공자의 API의 특정 세부 정보를 알 필요 없이 일관되고 예측 가능한 방식으로 모든 LLM 제공자(예: OpenAI, Anthropic 또는 OpenRouter)와 상호 작용할 수 있도록 보장합니다.

이는 시스템을 모듈화하고 새로운 LLM 제공자로 쉽게 확장할 수 있게 만드는 추상화의 핵심 원칙입니다.

## 주요 기능 및 구성 요소

### `LLMProviderClientBase` (추상 기본 클래스)

이것은 스크립트에 정의된 메인 클래스입니다.

-   **표준화된 초기화 (`__post_init__`)**:
    -   `__post_init__` 메소드는 Hydra 설정 객체(`cfg`)에서 공통 LLM 매개변수(예: `model_name`, `temperature`, `max_tokens`)를 자동으로 로드하고 인스턴스 속성으로 설정합니다. 이를 통해 모든 하위 클래스가 공통된 설정 속성 집합을 공유하도록 보장합니다.
    -   `_create_client` 메소드를 호출하여 하위 클래스가 특정 기본 클라이언트 객체(예: `openai.AsyncOpenAI`)를 생성하는 로직을 구현하도록 강제합니다.

-   **추상 메소드 ( "계약" )**:
    이 클래스는 여러 `@abstractmethod`를 정의합니다. `LLMProviderClientBase`를 상속하는 모든 클래스는 이러한 메소드에 대한 자체 구현을 **반드시** 제공해야 합니다. 이것이 인터페이스가 강제되는 방식입니다.
    -   `_create_client(...)`: 초기화된, 제공자별 클라이언트 라이브러리 객체를 반환해야 합니다.
    -   `_create_message(...)`: LLM 제공자에게 실제 API 호출을 하는 핵심 로직을 포함합니다.
    -   `process_llm_response(...)`: 제공자의 응답 객체의 특정 구조를 파싱하여 보조자의 메시지 내용을 추출하고 도구 사용 여부를 식별하는 방법을 알아야 합니다.
    -   `extract_tool_calls_info(...)`: 응답에서 요청된 도구 호출의 세부 정보(도구 이름, 인수 등)를 추출하는 방법을 알아야 합니다.
    -   `update_message_history(...)`: 도구 호출 결과를 포맷하여 다음 턴을 위해 제공자의 API가 예상하는 특정 형식으로 메시지 기록에 다시 추가하는 방법을 알아야 합니다.
    -   `handle_max_turns_reached_summary_prompt(...)`: 최대 턴 수에 도달했을 때 최종 요약 프롬프트를 처리하는 방법을 알아야 합니다.

### 구체적인 (공유) 메소드

기본 클래스는 또한 하위 클래스가 직접 사용하거나 상속할 수 있는 공유 로직을 가진 구체적인 메소드를 제공합니다.

-   **`create_message(...)`**: `Orchestrator`가 호출하는 공개 메소드입니다. 제공자별 `_create_message` 메소드를 호출하기 전에 모든 클라이언트에 공통적인 로직을 포함합니다.
-   **`_remove_tool_result_from_messages(...)`**: LLM의 컨텍스트 창을 초과하는 것을 방지하기 위해 대화 기록에서 오래된 도구 결과의 내용을 생략하여 토큰을 절약하는 전략을 구현하는 헬퍼 메소드입니다.
-   **`close()`**: 해당되는 경우 클라이언트의 네트워크 연결을 닫는 메소드입니다.

## 사용 방법

새로운 LLM 제공자(예: "AwesomeLLM")에 대한 지원을 추가하려는 개발자는 `src/llm/providers/` 디렉토리에 `awesome_llm_client.py`라는 새 파일을 생성합니다. 해당 파일 내에서 `AwesomeLLMClient(LLMProviderClientBase)` 클래스를 만들고 AwesomeLLM API와 상호 작용하는 특정 로직으로 필요한 모든 추상 메소드를 구현합니다. 작업이 완료되면 YAML 설정 파일에서 `provider_class`를 변경하는 것만으로 새 제공자를 사용할 수 있습니다.
