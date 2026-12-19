# langgraph release notes

Feature-focused release notes — new features and breaking changes only.
Source: https://github.com/langchain-ai/langgraph/releases

## 1.3.5 — 2026-12-18

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.3.5)

_Maintenance / bug-fix release — no feature changes._

## 1.3.4 — 2026-12-16

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.3.4)

- feat(langgraph): deprecate `step_timeout` on `invoke()` and `stream()` (#10205)

## 1.3.3 — 2026-12-12

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.3.3)

- feat(langgraph): deprecate v3 event streaming (#10137)

## 1.3.2 — 2026-12-10

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.3.2)

- feat(langgraph): wire TranscriptChannel into Pregel (#10097)
- feat(langgraph): add TranscriptChannel (#10089)

## 1.3.1 — 2026-12-10

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.3.1)

_Maintenance / bug-fix release — no feature changes._

## 1.3.0 — 2026-12-08

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.3.0)

- feat(langgraph): derive id-less input message ids from the run id (#9991)

## 1.2.25 — 2026-12-01

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25)

_Maintenance / bug-fix release — no feature changes._

## 1.2.24 — 2026-11-20

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.24)

_Maintenance / bug-fix release — no feature changes._

## 1.2.23 — 2026-11-19

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.23)

_Maintenance / bug-fix release — no feature changes._

## 1.2.22 — 2026-11-14

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.22)

_Maintenance / bug-fix release — no feature changes._

## 1.2.21 — 2026-11-12

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.21)

_Maintenance / bug-fix release — no feature changes._

## 1.2.20 — 2026-11-05

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.20)

- feat(langgraph): give each interrupt() in a task its own id (#9589)
- feat(langgraph): add a strict resume mode that refuses stale interrupt answers (#9574)

## 1.2.19 — 2026-10-30

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.19)

- feat(langgraph): list ToolNode tool names in graph node metadata (#9449)

## 1.2.18 — 2026-10-26

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.18)

- feat(langgraph): default delta snapshots to 100 updates (#9420). `DeltaChannel` now takes a full snapshot every 100 updates instead of 1000: faster reads on long threads, more storage. Pass `snapshot_frequency=1000` to keep the old behavior.

## 1.2.17 — 2026-10-24

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.17)

_Maintenance / bug-fix release — no feature changes._

## 1.2.16 — 2026-10-16

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.16)

- feat(checkpoint-postgres): add prune to PostgresSaver and AsyncPostgresSaver (#9290)

## 1.2.15 — 2026-10-12

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.15)

_Maintenance / bug-fix release — no feature changes._

## 1.2.14 — 2026-10-06

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.14)

_Maintenance / bug-fix release — no feature changes._

## 1.2.13 — 2026-10-05

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.13)

_Maintenance / bug-fix release — no feature changes._

## 1.2.12 — 2026-09-21

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.12)

- feat(langgraph): add response_schema to interrupt() (#8886)

## 1.2.11 — 2026-08-11

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.11)

- feat(langgraph): expose `trace_policy` on `add_node` (#8523)

## 1.2.10 — 2026-07-28

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.10)

- feat(langgraph): type v3 stream_events return and native projections (#8389)
- feat(langgraph): drop tags from TracePolicy (#8402)
- feat(langgraph): expose `trace_policy` on `add_node` (#8362)

## 1.2.9 — 2026-07-10

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.9)

_Maintenance / bug-fix release — no feature changes._

## 1.2.8 — 2026-07-06

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.8)

_Maintenance / bug-fix release — no feature changes._

## 1.2.7 — 2026-06-30

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.7)

_Maintenance / bug-fix release — no feature changes._

## 1.2.6 — 2026-06-18

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.6)

_Maintenance / bug-fix release — no feature changes._

## 1.2.5 — 2026-06-12

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.5)

_Maintenance / bug-fix release — no feature changes._

## 1.2.4 — 2026-06-02

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.4)

_Maintenance / bug-fix release — no feature changes._

## 1.2.3 — 2026-06-01

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.3)

- feat(langgraph): wire RemoteGraph.interleave to sdk-py interleave_projections (#7938)
- feat(langgraph): add v3 streaming support to RemoteGraph (#7927)
- feat(langgraph): name tool-dispatched subagents via lc_agent_name (#7928)
- feat(sdk-py): add websocket stream transports (#7830)
- feat(sdk-py): add messages and tool call projections (#7823)
- feat(sdk-py): add v3 streaming primitives and SSE transport (#7818)

## 1.2.2 — 2026-05-26

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.2)

_Maintenance / bug-fix release — no feature changes._

## 1.2.1 — 2026-05-21

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.1)

- feat(langgraph): add `before_builtins` opt-in for stream transformers (#7882)

## 1.2.0 — 2026-05-12

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.2.0)

- feat(langgraph): durable error-handler resume across host crashes (#7773)
- feat(langgraph): add set_node_defaults() to StateGraph (#7747)
- feat(checkpoint): force delta channel snapshot after max supersteps since last snapshot (#7746)
- feat(checkpoint-sqlite): override get_delta_channel_history with streaming walk (#7702)

## 1.1.10 — 2026-04-27

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.1.10)

- feat(prebuilt): allow ToolNode tools to return list[Command | ToolMessage] (#7596)

## 1.1.9 — 2026-04-21

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.1.9)

_Maintenance / bug-fix release — no feature changes._

## 1.1.8 — 2026-04-17

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.1.8)

_Maintenance / bug-fix release — no feature changes._

## 1.1.7 — 2026-04-17

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.1.7)

_Maintenance / bug-fix release — no feature changes._

## 1.1.6 — 2026-04-03

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.1.6)

_Maintenance / bug-fix release — no feature changes._

## 1.1.5 — 2026-04-03

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.1.5)

- feat: enhance runtime w/ more execution information (#7363)
- feat(cli):  add remote build support for langgraph deploy (#7234)

## 1.1.4 — 2026-03-31

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.1.4)

- feat: Add LangSmith integration metadata to langgraph (#7203)

## 1.1.3 — 2026-03-18

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.1.3)

- feat: add execution info to runtime (#7143)

## 1.1.2 — 2026-03-12

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.1.2)

- feat: add context for remote graph api (#7132)

## 1.1.1 — 2026-03-11

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.1.1)

_Maintenance / bug-fix release — no feature changes._

## 1.1.0 — 2026-03-10

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.1.0)

- feat: type safe stream/invoke w/ proper output type coercion (#6961)

## 1.0.10 — 2026-02-27

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.0.10)

_Maintenance / bug-fix release — no feature changes._

## 1.0.9 — 2026-02-19

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.0.9)

_Maintenance / bug-fix release — no feature changes._

## 1.0.8 — 2026-02-06

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.0.8)

_Maintenance / bug-fix release — no feature changes._

## 1.0.7 — 2026-01-22

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.0.7)

_Maintenance / bug-fix release — no feature changes._

## 1.0.6 — 2026-01-12

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.0.6)

- feat(checkpoint): Validate checkpointer type at compile time (#6586)

## 1.0.5 — 2025-12-12

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.0.5)

- feat(sdk-py): emit id as part of stream events (#6581)
- feat: custom encryption at rest (#6482)
- feat: Include pagination in assistants search response (#6526)

## 1.0.4 — 2025-11-25

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.0.4)

_Maintenance / bug-fix release — no feature changes._

## 1.0.3 — 2025-11-10

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.0.3)

- feat(docs): warn that `StateGraph` is a builder class (#6417)

## 1.0.2 — 2025-10-29

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.0.2)

- feat(langgraph): add Overwrite to bypass reducer (#6286)

## 1.0.1 — 2025-10-20

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.0.1)

_Maintenance / bug-fix release — no feature changes._

## 1.0.0 — 2025-10-17

[Release on GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.0.0)

- feat: adding cursory Python 3.14 support (#6298)
