# langchain release notes

Feature-focused release notes — new features and breaking changes only.
Source: https://github.com/langchain-ai/langchain/releases

## 1.7.0 — 2026-12-15

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.0)

- feat(langchain): deprecate the agent's v3 event streaming hooks (#42405)

## 1.6.0 — 2026-12-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.6.0)

- feat(langchain): add native tool search mode (#42248)
- feat(langchain): search tools added per user in `ToolSearchMiddleware` (#42213)
- feat(langchain): add search-only loading to tool search (#42208)
- feat(langchain): add dispatch loading to tool search (#42057)
- feat(langchain): add embedding retriever for tool search (#42056)
- feat(langchain): add client-side tool search middleware (#42055)
- feat(langchain): add `fallback_on` to `ModelFallbackMiddleware` (#42349)

## 1.5.3 — 2026-12-09

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3)

- feat(core): raise `IncompleteStreamError` when a stream ends without a finish signal (#42321)
- feat(langchain): time out stalled MCP calls and return failures to the model (#42249)
- feat(core): give every `BaseMessage` an id by default (#42073)

## 1.5.2 — 2026-11-18

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.2)

- feat(langchain): tag synthetic HITL tool messages with source metadata (#41928)

## 1.5.1 — 2026-11-18

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.1)

_Maintenance / bug-fix release — no feature changes._

## 1.5.0 — 2026-11-11

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.0)

- feat(langchain): Remove EOL'd Python 3.10 from langchain_v1 (#41301)
- feat(langchain): add model router and auto mode middleware (#41766)

## 1.4.10 — 2026-11-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.10)

_Maintenance / bug-fix release — no feature changes._

## 1.4.9 — 2026-11-04

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.9)

- feat(core): standardize model refusal content blocks (#41582)

## 1.4.8 — 2026-11-02

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.8)

_Maintenance / bug-fix release — no feature changes._

## 1.4.7 — 2026-10-21

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.7)

- feat(core,langchain,standard-tests): read `tool-call-delta` in stream consumers (#41246)
- feat(core): accept address inside LangChainTracer (#41006)

## 1.4.6 — 2026-10-14

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.6)

- feat(langchain): add opt-in per-call interrupts to HITL middleware (#41062)

## 1.4.5 — 2026-10-12

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.5)

- feat(langchain): accept `summarizer` in `SummarizationMiddleware` (#41225)

## 1.4.4 — 2026-10-08

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.4)

_Maintenance / bug-fix release — no feature changes._

## 1.4.3 — 2026-09-28

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.3)

- feat(langchain): support Bedrock Mantle chat models in `init_chat_model` (#40837)

## 1.4.2 — 2026-09-18

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.2)

_Maintenance / bug-fix release — no feature changes._

## 1.4.1 — 2026-09-16

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.1)

_Maintenance / bug-fix release — no feature changes._

## 1.4.0 — 2026-09-03

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.0)

- feat(langchain): `langchain.mcp` namespace, `MCPAdapter` (#39939)

## 1.3.18 — 2026-08-27

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.18)

_Maintenance / bug-fix release — no feature changes._

## 1.3.17 — 2026-08-25

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.17)

_Maintenance / bug-fix release — no feature changes._

## 1.3.16 — 2026-08-20

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.16)

- feat(core): add standard model exception types (#39538)
- feat(langchain): support custom token_counter in ContextEditingMiddleware (#39754)

## 1.3.15 — 2026-08-11

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.15)

- feat(langchain): expose `trace_policy` on `AgentMiddleware` (#38910)
- feat(langchain): add `state_schema` param to `wrap_tool_call` (#39292)
- feat(langchain): filter internal middleware model calls from `messages` projection (#39252)
- feat(langchain): add LangSmith provider to `init_chat_model` (#39224)
- feat(core): add `reasoning_effort` as a standard chat model parameter (#38887)

## 1.3.14 — 2026-07-16

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.14)

- feat(langchain): `ToolErrorMiddleware` (#38781)

## 1.3.13 — 2026-07-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.13)

- feat(langchain): add `meta` extra and support langchain-meta in init_chat_model (#38786)
- feat(openai): support explicit prompt caching (#38762)

## 1.3.12 — 2026-07-08

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.12)

_Maintenance / bug-fix release — no feature changes._

## 1.3.11 — 2026-06-22

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.11)

_Maintenance / bug-fix release — no feature changes._

## 1.3.10 — 2026-06-18

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.10)

_Maintenance / bug-fix release — no feature changes._

## 1.3.9 — 2026-06-12

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.9)

_Maintenance / bug-fix release — no feature changes._

## 1.3.8 — 2026-06-12

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.8)

_Maintenance / bug-fix release — no feature changes._

## 1.3.7 — 2026-06-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.7)

- feat(langchain): add `ProviderToolSearchMiddleware` (#37969)

## 1.3.6 — 2026-06-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.6)

_Maintenance / bug-fix release — no feature changes._

## 1.3.5 — 2026-06-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.5)

- feat(langchain): port AND-capable trigger conditions to `SummarizationMiddleware` (#34576)
- feat(openai): support `apply_patch` built-in tool (#37157)

## 1.3.4 — 2026-06-02

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.4)

_Maintenance / bug-fix release — no feature changes._

## 1.3.3 — 2026-06-02

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.3)

- feat(langchain): project subagent runs onto typed run.subagents channel (#37739)
- feat(langchain): add `interrupt_mode` and `when` predicate to `HumanInTheLoopMiddleware` (#37579)

## 1.3.2 — 2026-05-26

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.2)

- feat(langchain): redact streamed PII in flight on `PIIMiddleware` (#37616)
- feat(langchain): register stream transformers on middleware (#37591)

## 1.3.1 — 2026-05-15

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.1)

_Maintenance / bug-fix release — no feature changes._

## 1.3.0 — 2026-05-12

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.0)

_Maintenance / bug-fix release — no feature changes._

## 1.2.18 — 2026-05-08

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.18)

_Maintenance / bug-fix release — no feature changes._

## 1.2.17 — 2026-04-30

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.17)

- feat(langchain): add `respond` decision to HITL middleware (#37095)

## 1.2.16 — 2026-04-29

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.16)

- feat(core): add content-block-centric streaming (v2) (#36834)
- feat(langchain): `ls_agent_type` tag on `create_agent` calls (#36774)

## 1.2.15 — 2026-04-03

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.15)

_Maintenance / bug-fix release — no feature changes._

## 1.2.14 — 2026-03-31

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.14)

_Maintenance / bug-fix release — no feature changes._

## 1.2.13 — 2026-03-19

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.13)

- feat: Add LangSmith integration metadata to create_agent and init_chat_model (#35810)

## 1.2.12 — 2026-03-11

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.12)

- feat: tracing for wrap model + tool call (#35765)

## 1.2.11 — 2026-03-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.11)

- feat(openai): support automatic server-side compaction (#35212)
- feat(openrouter): add `langchain-openrouter` provider package (#35211)

## 1.2.10 — 2026-02-10

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.10)

_Maintenance / bug-fix release — no feature changes._

## 1.2.9 — 2026-02-06

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.9)

- feat: support state updates from `wrap_model_call` with command(s) (#35033)
- feat: threading context through `create_agent` flows + middleware (#34978)

## 1.2.8 — 2026-02-02

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.8)

- feat(langchain): add `ToolCallRequest` to middleware exports (#34894)

## 1.2.7 — 2026-01-23

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.7)

- feat: dynamic tool registration via middleware (#34842)

## 1.2.6 — 2026-01-16

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.6)

_Maintenance / bug-fix release — no feature changes._

## 1.2.5 — 2026-01-16

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.5)

- feat(langchain): update summarization prompt (#34754)

## 1.2.4 — 2026-01-14

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.4)

- feat(langchain): add `state` to `_ModelRequestOverrides` (#34692)

## 1.2.3 — 2026-01-08

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.3)

_Maintenance / bug-fix release — no feature changes._

## 1.2.2 — 2026-01-07

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.2)

_Maintenance / bug-fix release — no feature changes._

## 1.2.1 — 2026-01-07

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.1)

- feat(langchain): enhance `init_chat_model` with improved validation (#34226)
- feat(langchain): Add support to `google_genai` provider in `init_embeddings` (#34388)
- feat(infra): add CI check for out of date lockfiles (#34397)

## 1.2.0 — 2025-12-15

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.0)

- feat(langchain,openai): add strict flag to ProviderStrategy structured output (#34149)
- feat(core,anthropic): `extras` on `BaseTool` (#34120)

## 1.1.3 — 2025-12-08

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.1.3)

- feat: add agent name to `AIMessage` (#34254)
- feat(anthropic): add `effort` support (#34116)
- feat(langchain): add support for Upstage (Solar) in `init_chat_model` (#34220)

## 1.1.2 — 2025-12-04

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.1.2)

_Maintenance / bug-fix release — no feature changes._

## 1.1.1 — 2025-12-04

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.1.1)

- feat: Use uuid7 for run ids (#34172)

## 1.1.0 — 2025-11-24

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.1.0)

- feat(langchain): support `SystemMessage` in `create_agent`'s `system_prompt` (#34055)
- feat(model-profiles): distribute data across packages (#34024)
- feat: `ModelRetryMiddleware` (#34027)
- feat(langchain): reference model profiles for provider strategy (#33974)
- feat: refactor tests coverage (#33927)
- feat(langchain): support async summarization in SummarizationMiddleware (#33918)
- feat(langchain): (SummarizationMiddleware) support use of model context windows when triggering summarization (#33825)

## 1.0.8 — 2025-11-19

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.0.8)

_Maintenance / bug-fix release — no feature changes._

## 1.0.7 — 2025-11-14

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.0.7)

_Maintenance / bug-fix release — no feature changes._

## 1.0.6 — 2025-11-14

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.0.6)

_Maintenance / bug-fix release — no feature changes._

## 1.0.5 — 2025-11-07

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.0.5)

_Maintenance / bug-fix release — no feature changes._

## 1.0.4 — 2025-11-06

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.0.4)

- feat(langchain): add `model-profiles` as optional dependency (#33794)

## 1.0.3 — 2025-10-29

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.0.3)

- feat: support structured output retry middleware (#33663)
- feat(langchain): export `UsageMetadata` (#33692)

## 1.0.2 — 2025-10-21

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.0.2)

_Maintenance / bug-fix release — no feature changes._

## 1.0.1 — 2025-10-20

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.0.1)

_Maintenance / bug-fix release — no feature changes._

## 1.0.0 — 2025-10-17

[Release on GitHub](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.0.0)

- feat(langchain_v1): Python 3.14 support (#33560)
- feat(langchain_v1): Add ShellToolMiddleware and ClaudeBashToolMiddleware (#33527)
- feat(langchain): file-search middleware (#33551)
- feat(langchain_v1): tool retry middleware (#33503)
- feat(langchain_v1): injected runtime (#33500)
- feat(langchain_v1): add async implementations to wrap_model_call (#33467)
- feat(langchain_v1): add override to model request and tool call request (#33465)
- feat(langchain_v1): add async implementation for wrap_tool_call (#33420)
- feat(langchain_v1): expand message exports (#33419)
- feat(langchain_v1): tool emulator (#33357)
- feat(langchain_v1): refactoring HITL API (#33397)
- feat(langchain_v1): add on_tool_call middleware hook (#33329)
- feat(langchain_v1): on_model_call middleware (#33328)
- feat(langchain_v1): simplify to use ONE agent (#33302)
- feat(langchain_v1): `before_agent` and `after_agent` hooks (#33279)
- feat(langchain_v1): Implement Context Editing Middleware  (#33267)
- feat(openai): enable stream_usage when using default base URL and client (#33205)
- feat(langchain_v1): Add retry_model_request middleware hook, add ModelFallbackMiddleware (#33275)
- feat(langchain_v1): add llm selection middleware (#33272)
- feat(langchain_v1): represent server side tools in modifyModelRequest and update tool handling (#33274)
- feat(langchain_v1): Implement PIIMiddleware (#33271)
- feat(langchain_v1): Add ToolCallLimitMiddleware (#33269)
- feat(langchain_v1): implement nicer devx for dynamic prompt (#33264)
- feat(langchain_v1): description generator for HITL middleware (#33195)
- **[breaking]** chore(core,langchain,langchain_v1)!: remove globals from langchain-v1, update globals in langchain-classic, langchain-core (#33251)
- **[breaking]** chore(langchain_v1)!: Remove ToolNode from agents (#33250)
- feat(langchain): model call limits (#33178)
- feat(langchain_v1): update messages namespace (#33207)
- feat(langchain): use decorators for jumps instead (#33179)
- feat(langchain_v1): add `async` support for `create_agent` (#33175)
- feat(langchain): Using Structured Response as Key in Output Schema for Middleware Agent (#33159)
- feat(langchain): todo middleware (#33152)
- feat(langchain): improvements to anthropic prompt caching (#33058)
- feat(langchain): new decorator pattern for dynamically generated middleware (#33053)
- feat(langchain): dynamic system prompt middleware (#33006)
- feat(langchain): improved HITL patterns (#32996)
- feat(langchain): support PEP604 ( `|` union) in tool node error handlers (#32861)
- feat(langchain): middleware support in `create_agent` (#32828)
- feat(langchain): revamped `create_react_agent` (#32705)
- feat(openai): `minimal` and `verbosity` (#32455)
- feat(langchain): add stuff and map reduce chains (#32333)
- feat(docs): improve devx, fix `Makefile` targets (#32237)
