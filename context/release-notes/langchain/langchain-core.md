# langchain-core release notes

Feature-focused release notes — new features and breaking changes only.
Source: https://github.com/langchain-ai/langchain/releases

## 1.9.5 — 2026-12-14

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.5)

- feat(core): deprecate v3 `stream_events` on chat models (#42404)

## 1.9.4 — 2026-12-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.4)

_Maintenance / bug-fix release — no feature changes._

## 1.9.3 — 2026-12-09

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.3)

- feat(core): raise `IncompleteStreamError` when a stream ends without a finish signal (#42321)
- feat(core): accept a single message as model input (#42301)

## 1.9.2 — 2026-12-07

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.2)

_Maintenance / bug-fix release — no feature changes._

## 1.9.1 — 2026-12-04

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.1)

- feat(core): send explicit cancelled/interrupted run status from tracer (#41785)

## 1.9.0 — 2026-12-03

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.0)

- feat(core): give every `BaseMessage` an id by default (#42073)
- feat(core): prepare message ids for an auto-generated default (#42069)
- feat(core): expose prompt-cache policies in model profiles (#42204)

## 1.8.5 — 2026-11-25

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.8.5)

_Maintenance / bug-fix release — no feature changes._

## 1.8.4 — 2026-11-19

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.8.4)

- feat(core): standardize finish reason on message-finish events (#41926)
- feat(langchain): tag synthetic HITL tool messages with source metadata (#41928)

## 1.8.3 — 2026-11-18

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.8.3)

_Maintenance / bug-fix release — no feature changes._

## 1.8.2 — 2026-11-17

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.8.2)

- feat(core): add `headers` to `langsmith_gateway` and ignore proxies (#41900)

## 1.8.1 — 2026-11-15

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.8.1)

- feat(core): per-context LangSmith gateway override via `langsmith_gateway` (#41836)

## 1.8.0 — 2026-11-11

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.8.0)

- feat(core): Remove EOL Python 3.10 support (#41267)
- feat(core): add decision models (#41765)

## 1.7.7 — 2026-11-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.7.7)

_Maintenance / bug-fix release — no feature changes._

## 1.7.6 — 2026-11-05

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.7.6)

_Maintenance / bug-fix release — no feature changes._

## 1.7.5 — 2026-11-04

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.7.5)

- feat(core): translate Gemini safety blocks to refusal content blocks (#41658)
- feat(core): standardize model refusal content blocks (#41582)

## 1.7.4 — 2026-11-02

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.7.4)

_Maintenance / bug-fix release — no feature changes._

## 1.7.3 — 2026-10-29

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.7.3)

_Maintenance / bug-fix release — no feature changes._

## 1.7.2 — 2026-10-29

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.7.2)

- feat(core): add `add_notification_metadata` and `get_notification_metadata` (#41540)

## 1.7.1 — 2026-10-28

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.7.1)

_Maintenance / bug-fix release — no feature changes._

## 1.7.0 — 2026-10-22

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.7.0)

- feat(core): emit `tool-call-delta` for streamed tool-call args (#41257)

## 1.6.13 — 2026-10-21

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.13)

- feat(core,langchain,standard-tests): read `tool-call-delta` in stream consumers (#41246)

## 1.6.12 — 2026-10-16

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.12)

_Maintenance / bug-fix release — no feature changes._

## 1.6.11 — 2026-10-15

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.11)

- feat(core): accept address inside LangChainTracer (#41006)

## 1.6.10 — 2026-10-12

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.10)

- feat(core,anthropic,openai): declare mid-conversation support in model profiles (#41180)

## 1.6.9 — 2026-10-08

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.9)

- feat(core): accept a callable in with_retry (#41158)

## 1.6.8 — 2026-10-08

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.8)

_Maintenance / bug-fix release — no feature changes._

## 1.6.7 — 2026-10-06

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.7)

_Maintenance / bug-fix release — no feature changes._

## 1.6.6 — 2026-09-29

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.6)

_Maintenance / bug-fix release — no feature changes._

## 1.6.5 — 2026-09-24

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.5)

_Maintenance / bug-fix release — no feature changes._

## 1.6.4 — 2026-09-21

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.4)

_Maintenance / bug-fix release — no feature changes._

## 1.6.3 — 2026-09-11

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.3)

- feat(core): Allow model name and provider tracing metadata override based on gateway response (#40406)

## 1.6.2 — 2026-09-04

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.2)

- feat(openai): support async tools (#40208)

## 1.6.1 — 2026-08-27

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.1)

- feat(core): propagate gateway information on error path (#39829)

## 1.6.0 — 2026-08-19

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.6.0)

- feat(core): add standard model exception types (#39538)

## 1.5.6 — 2026-08-17

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.5.6)

- feat(core): incorporate gateway metadata to traces (#39703)

## 1.5.5 — 2026-08-14

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.5.5)

_Maintenance / bug-fix release — no feature changes._

## 1.5.4 — 2026-08-11

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.5.4)

_Maintenance / bug-fix release — no feature changes._

## 1.5.3 — 2026-07-30

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.5.3)

_Maintenance / bug-fix release — no feature changes._

## 1.5.2 — 2026-07-28

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.5.2)

_Maintenance / bug-fix release — no feature changes._

## 1.5.1 — 2026-07-23

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.5.1)

- feat(anthropic,fireworks,openai): support langsmith gateway through env var (#38742)

## 1.5.0 — 2026-07-21

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.5.0)

- feat(core): add `reasoning_effort` as a standard chat model parameter (#38887)

## 1.4.9 — 2026-07-08

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.4.9)

_Maintenance / bug-fix release — no feature changes._

## 1.4.8 — 2026-06-18

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.4.8)

_Maintenance / bug-fix release — no feature changes._

## 1.4.7 — 2026-06-12

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.4.7)

_Maintenance / bug-fix release — no feature changes._

## 1.4.6 — 2026-06-11

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.4.6)

- feat(core,partners): add package version tracking to tracing metadata (#35295)

## 1.4.5 — 2026-06-11

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.4.5)

- feat(standard-tests): validate tool call chunks during streaming (#34707)

## 1.4.4 — 2026-06-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.4.4)

_Maintenance / bug-fix release — no feature changes._

## 1.4.3 — 2026-06-09

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.4.3)

- feat(openai): support `apply_patch` built-in tool (#37157)

## 1.4.2 — 2026-06-08

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.4.2)

- feat(core): deprecate problematic `dict()` method (#31685)

## 1.4.1 — 2026-06-05

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.4.1)

_Maintenance / bug-fix release — no feature changes._

## 1.4.0 — 2026-05-11

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.4.0)

- feat(core): support vertexai standard content (#33521)
- feat(core): include original block type in server tool results for google-genai (#33502)
- feat(groq): support built-in tools in message content (#33459)
- **[breaking]** chore(core,langchain,langchain_v1)!: remove globals from langchain-v1, update globals in langchain-classic, langchain-core (#33251)
- feat(core): add optional include_id param to convert_to_openai_messages function (#33242)

## 1.3.3 — 2026-05-05

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.3.3)

_Maintenance / bug-fix release — no feature changes._

## 1.3.2 — 2026-04-24

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.3.2)

- feat(core): add content-block-centric streaming (v2) (#36834)

## 1.3.1 — 2026-04-23

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.3.1)

- feat(core): allow _format_output to pass through list of ToolOutputMixin instances (#36963)
- feat(core): Update inheritance behavior for tracer metadata for special keys (#36900)

## 1.3.0 — 2026-04-17

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.3.0)

- feat(core): Add chat model and LLM invocation params to traceable metadata (#36771)

## 1.2.31 — 2026-04-16

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.31)

_Maintenance / bug-fix release — no feature changes._

## 1.2.30 — 2026-04-15

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.30)

_Maintenance / bug-fix release — no feature changes._

## 1.2.29 — 2026-04-14

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.29)

_Maintenance / bug-fix release — no feature changes._

## 1.2.28 — 2026-04-08

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.28)

_Maintenance / bug-fix release — no feature changes._

## 1.2.27 — 2026-04-07

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.27)

_Maintenance / bug-fix release — no feature changes._

## 1.2.26 — 2026-04-03

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.26)

- feat(core): add `ChatBaseten` to serializable mapping (#36510)

## 1.2.25 — 2026-04-02

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.25)

_Maintenance / bug-fix release — no feature changes._

## 1.2.24 — 2026-04-01

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.24)

- feat(core): impute placeholder filenames for OpenAI file inputs (#36433)

## 1.2.23 — 2026-03-27

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.23)

_Maintenance / bug-fix release — no feature changes._

## 1.2.22 — 2026-03-24

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.22)

_Maintenance / bug-fix release — no feature changes._

## 1.2.21 — 2026-03-23

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.21)

_Maintenance / bug-fix release — no feature changes._

## 1.2.20 — 2026-03-18

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.20)

- feat: Add LangSmith integration metadata to create_agent and init_chat_model (#35810)
- feat(core): harden anti-ssrf (#35960)

## 1.2.19 — 2026-03-13

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.19)

_Maintenance / bug-fix release — no feature changes._

## 1.2.18 — 2026-03-09

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.18)

- feat(openai): support tool search (#35582)

## 1.2.17 — 2026-03-02

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.17)

_Maintenance / bug-fix release — no feature changes._

## 1.2.16 — 2026-02-25

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.16)

_Maintenance / bug-fix release — no feature changes._

## 1.2.15 — 2026-02-23

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.15)

- feat(anthropic): add ChatAnthropicBedrock wrapper (#35091)

## 1.2.14 — 2026-02-19

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.14)

_Maintenance / bug-fix release — no feature changes._

## 1.2.13 — 2026-02-15

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.13)

- feat(openrouter): add `langchain-openrouter` provider package (#35211)

## 1.2.12 — 2026-02-12

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.12)

_Maintenance / bug-fix release — no feature changes._

## 1.2.11 — 2026-02-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.11)

_Maintenance / bug-fix release — no feature changes._

## 1.2.10 — 2026-02-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.10)

- feat(core): add ContextOverflowError, raise in anthropic and openai (#35099)
- feat(model-profiles): add `text_inputs` and `text_outputs` (#35084)
- feat(core): count tokens from tool schemas in `count_tokens_approximately` (#35098)

## 1.2.9 — 2026-02-05

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.9)

- feat(core): allow scaling by reported usage when counting tokens approximately (#34996)

## 1.2.8 — 2026-02-02

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.8)

- feat(core): add multimodal support to count_tokens_approximately (#34883)
- feat(core): add XML format option for `get_buffer_string` (#34802)

## 1.2.7 — 2026-01-09

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.7)

- feat(core): add more file extensions to ignore in HTML link extraction (#34552)
- feat(core): support custom message separator in get_buffer_string() (#34569)

## 1.2.6 — 2026-01-02

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.6)

_Maintenance / bug-fix release — no feature changes._

## 1.2.5 — 2025-12-22

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.5)

- feat(core): add PEP 702 `__deprecated__` attribute support to `@deprecated` (#34257)
- feat(core): automatically count and store meta for tool call count (#33756)
- feat(core): add `'approximate'` alias in place of `count_tokens_approximately` (#33045)

## 1.2.4 — 2025-12-19

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.4)

- feat(core): add `usage_metadata` to metadata in `LangChainTracer` (#34414)

## 1.2.3 — 2025-12-18

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.3)

- feat(infra): add CI check for out of date lockfiles (#34397)

## 1.2.2 — 2025-12-16

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.2)

_Maintenance / bug-fix release — no feature changes._

## 1.2.1 — 2025-12-15

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.1)

_Maintenance / bug-fix release — no feature changes._

## 1.2.0 — 2025-12-12

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.2.0)

- feat(core,anthropic): `extras` on `BaseTool` (#34120)

## 1.1.3 — 2025-12-09

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.1.3)

_Maintenance / bug-fix release — no feature changes._

## 1.1.2 — 2025-12-08

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.1.2)

- feat(core): support google maps grounding in genai block translator (#34244)

## 1.1.1 — 2025-12-04

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.1.1)

- feat: Use uuid7 for run ids (#34172)

## 1.1.0 — 2025-11-21

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.1.0)

- feat(model-profiles): distribute data across packages (#34024)

## 1.0.7 — 2025-11-19

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.0.7)

_Maintenance / bug-fix release — no feature changes._

## 1.0.6 — 2025-11-19

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.0.6)

- feat(core): add proxy support for mermaid png rendering (#32400)

## 1.0.5 — 2025-11-14

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.0.5)

_Maintenance / bug-fix release — no feature changes._

## 1.0.4 — 2025-11-07

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.0.4)

- feat(core): support draw subgraph using pygraphviz (#32966)

## 1.0.3 — 2025-11-03

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.0.3)

- feat(core): mint langchain-model-profiles and add profile property to `BaseChatModel` (#33728)

## 1.0.2 — 2025-10-29

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.0.2)

- feat(langchain): export `UsageMetadata` (#33692)

## 1.0.1 — 2025-10-24

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.0.1)

- feat(core): automatic set required to include all properties in strict mode (#32930)

## 1.0.0 — 2025-10-17

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.0.0)

_Maintenance / bug-fix release — no feature changes._
