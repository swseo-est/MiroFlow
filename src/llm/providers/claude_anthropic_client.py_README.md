# 파이썬 스크립트: src/llm/providers/claude_anthropic_client.py

이 스크립트는 `LLMProviderClientBase` 추상 클래스의 구체적인 구현인 `ClaudeAnthropicClient` 클래스를 포함합니다. 이 클래스는 Anthropic의 Claude 모델 시리즈와의 모든 상호 작용을 처리하도록 특별히 설계되었습니다.

## 목적 및 기능

이 클래스는 `GPTOpenAIClient`와 마찬가지로 **어댑터** 역할을 합니다. `Orchestrator`로부터의 일반적인 요청을 Anthropic의 Messages API가 요구하는 특정 형식으로 변환하고, 그 응답을 다시 프레임워크의 표준 형식으로 변환합니다.

## 추상 인터페이스의 구현

이 클래스는 `LLMProviderClientBase`에 정의된 모든 추상 메소드에 대한 구체적인 구현을 제공하며, Anthropic API의 고유한 특징을 반영합니다.

-   **`_create_client(...)`**:
    -   `anthropic` 파이썬 라이브러리의 공식 `AsyncAnthropic` 클라이언트 인스턴스를 초기화하고 반환합니다.

-   **`_create_message(...)`**:
    -   Anthropic API의 고유한 호출 방식을 처리합니다.
    -   **시스템 프롬프트 처리**: `messages` 목록과 별개인 전용 `system` 매개변수를 사용하여 시스템 프롬프트를 전달합니다.
    -   **도구 사용 방식**: OpenAI의 `tools` 매개변수와 달리, 이 클라이언트는 도구 정의를 시스템 프롬프트의 일부로 포함시켜야 합니다. 모델은 구조화된 객체가 아닌, 특정 XML 태그 (`<tool_code>...</tool_code>`) 형식의 텍스트로 도구 호출을 응답하도록 학습됩니다.
    -   **복원력**: `tenacity` 라이브러리의 `@retry` 데코레이터를 사용하여 네트워크 오류에 대한 자동 재시도를 구현합니다.
    -   **캐시 제어**: Anthropic의 `cache_control` 기능을 활용하여 특정 프롬프트가 캐시되지 않도록 하여 동적인 상호작용을 지원합니다.

-   **`process_llm_response(...)`**:
    -   Anthropic 응답 객체의 `content` 블록들을 순회합니다. `text` 블록과 `tool_use` 블록을 추출하여 Anthropic API가 다음 턴에 기대하는 형식으로 메시지 기록에 추가합니다.

-   **`extract_tool_calls_info(...)`**:
    -   구조화된 `tool_calls` 객체를 받는 대신, 이 메소드는 LLM이 생성한 원시 텍스트 응답을 파싱하여 `<tool_code>` 태그를 찾고 그 안에서 도구 이름과 인수를 추출해야 합니다. 이를 위해 `parsing_utils` 유틸리티를 사용합니다.

-   **`update_message_history(...)`**:
    -   실행된 모든 도구의 결과를 단일 텍스트 블록으로 병합합니다. 그런 다음, 이 텍스트 블록을 포함하는 단일 `user` 역할의 메시지를 대화 기록에 추가하는데, 이것이 Claude 모델에 도구 실행 결과를 제공하는 표준 방식입니다.

-   **`handle_max_turns_reached_summary_prompt(...)`**:
    -   대화가 사용자 턴에서 끝날 경우, 요약 프롬프트를 마지막 사용자 메시지와 병합하는 특별한 로직을 가지고 있습니다.

이 클라이언트는 `LLMProviderClientBase` 추상화가 어떻게 `Orchestrator`의 로직을 변경하지 않고도 완전히 다른 API 구조(OpenAI와 Anthropic)를 수용할 수 있는지를 보여주는 훌륭한 예입니다.
