Classv1.9.1 (latest)●Since v1.6

# ChatAnthropic

Anthropic (Claude) chat models.

See the [LangChain docs for `ChatAnthropic`](https://docs.langchain.com/oss/python/integrations/chat/anthropic)
for tutorials, feature walkthroughs, and examples.

See the [Claude Platform docs](https://platform.claude.com/docs/en/about-claude/models/overview)
for a list of the latest models, their capabilities, and pricing.

```python
ChatAnthropic()
```

## Bases

`BaseChatModel`

**Example:**

```python
# pip install -U langchain-anthropic
# export ANTHROPIC_API_KEY="your-api-key"

from langchain_anthropic import ChatAnthropic

model = ChatAnthropic(
    model="claude-sonnet-5-5",
    # reasoning_effort=,
    # max_tokens=,
    # timeout=,
    # max_retries=,
    # base_url="...",
    # Refer to API reference for full list of parameters
)
```

**Add a tool mid-conversation:**

```python
from langchain_core.messages import HumanMessage, SystemMessage
from langchain_anthropic import ChatAnthropic

model = ChatAnthropic(model="claude-opus-5-5")
model.invoke(
    [
        HumanMessage("What time is it?"),
        SystemMessage(
            [
                {
                    "type": "tool_addition",
                    "tool": {
                        "type": "tool_definition",
                        "definition": {
                            "name": "get_time",
                            "description": "Get the current time.",
                            "input_schema": {
                                "type": "object",
                                "properties": {},
                            },
                        },
                    },
                }
            ]
        ),
    ]
)
```

**Custom HTTP or SDK clients:**

Pass an HTTP client to change how requests are sent (TLS, transports,
per-request auth) while the model keeps its own connection settings. Pass
an SDK client to take over the connection entirely, for example to call
Claude on Bedrock or Vertex AI.

```python
import anthropic
from langchain_anthropic import ChatAnthropic

# HTTP layer only: base URL, key, timeout and retries still come from here.
# anthropic.Default(Async)HttpxClient always matches the HTTP library the
# installed SDK uses (httpx2 for anthropic>=1, httpx before).
model = ChatAnthropic(
    model="claude-sonnet-5-5",
    http_client=anthropic.DefaultHttpxClient(verify="/path/to/ca.pem"),
    http_async_client=anthropic.DefaultAsyncHttpxClient(verify="/path/to/ca.pem"),
)

# Whole SDK client: connection settings come from the client instead.
model = ChatAnthropic(
    model="anthropic.claude-sonnet-5-5",
    client=anthropic.AnthropicBedrock(aws_region="us-east-1"),
    async_client=anthropic.AsyncAnthropicBedrock(aws_region="us-east-1"),
)
```

**Note:**

Any param which is not explicitly supported will be passed directly to
[`Anthropic.messages.create(...)`](https://platform.claude.com/docs/en/api/python/messages/create)
each time to the model is invoked.

## Used in Docs

* [Build a SQL assistant with on-demand skills](https://docs.langchain.com/oss/python/langchain/multi-agent/skills-sql-assistant)
* [How to filter experiments in the UI](https://docs.langchain.com/langsmith/filter-experiments-ui)
* [Human-in-the-loop](https://docs.langchain.com/oss/python/deepagents/human-in-the-loop)
* [MESSAGE_COERCION_FAILURE](https://docs.langchain.com/oss/python/langchain/errors/MESSAGE_COERCION_FAILURE)
* [Models](https://docs.langchain.com/oss/python/langchain/models)

+12 more

## Attributes

### [model_config](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/model_config)

### [model: str](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/model)

Model name to use.

### [max_tokens: int | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/max_tokens)

Denotes the number of tokens to predict per generation.

If not specified, this is set dynamically using the model's `max_output_tokens`
from its model profile.

See docs on [model profiles](https://docs.langchain.com/oss/python/langchain/models#model-profiles)
for more information.

### [temperature: float | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/temperature)

A non-negative float that tunes the degree of randomness in generation.

### [top_k: int | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/top_k)

Number of most likely tokens to consider at each step.

### [top_p: float | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/top_p)

Total probability mass of tokens to consider at each step.

### [default_request_timeout: float | anthropic.Timeout | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/default_request_timeout)

Timeout for requests to Claude API, in seconds or as an `anthropic.Timeout`.

`None` (the default) means no timeout. When left unset and `http_client` /
`http_async_client` is passed with its own non-default timeout, that client's
timeout applies. Values `<= 0` are ignored, leaving the SDK default (10 minutes).

### [max_retries: int](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/max_retries)

Number of retries allowed for requests sent to the Claude API.

### [stop_sequences: list[str] | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/stop_sequences)

Default stop sequences.

### [anthropic_api_url: str | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/anthropic_api_url)

Base URL for API requests. Only specify if using a proxy or service emulator.

If a value isn't passed in, will attempt to read the value first from
`ANTHROPIC_API_URL` and if that is not set, `ANTHROPIC_BASE_URL`.

If `LANGSMITH_GATEWAY` is set, it is used as a fallback after those env vars.

### [anthropic_api_key: SecretStr](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/anthropic_api_key)

Automatically read from env var `ANTHROPIC_API_KEY` if not provided.

If `LANGSMITH_GATEWAY` is enabled and the base URL points at the gateway,
`LANGSMITH_GATEWAY_API_KEY` is used instead.

### [anthropic_auth_token: SecretStr | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/anthropic_auth_token)

Bearer token, forwarded to the anthropic client as `auth_token`.

For deployments that authenticate with an `Authorization: Bearer`
credential instead of an API key. Not read from the environment here: when
no explicit credential is configured on this model, the anthropic SDK's own
resolution reads `ANTHROPIC_AUTH_TOKEN` (see `credentials`).

### [credentials: Any | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/credentials)

An anthropic SDK credentials provider (`anthropic.lib.credentials`
`AccessTokenProvider`), forwarded verbatim to the client.

Enables authentication modes where no static API key exists, such as
workload identity federation, where the provider mints short-lived access
tokens on demand.

When none of `api_key`, `auth_token`, or `credentials` is set, client
construction defers to the anthropic SDK's own credential resolution:
`ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` environment variables,
profiles, and workload identity federation environment variables. If a
static credential is supplied alongside a provider, the SDK logs a warning
and the static credential wins.

Not serialized: a model saved with `dumpd` or `dumps` and loaded again has
no provider, so pass `credentials` again after loading.

### [anthropic_proxy: str | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/anthropic_proxy)

Proxy to use for the Anthropic clients, will be used for every API call.

If not provided, will attempt to read from the `ANTHROPIC_PROXY` environment
variable.

### [default_headers: Mapping[str, str] | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/default_headers)

Headers to pass to the Anthropic clients, will be used for every API call.

### [http_client: Any | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/http_client)

HTTP client for sync invocations, passed to the Anthropic SDK as is.

Use it for custom TLS (`verify=`, CA bundles, mTLS), transports, connection
limits, or per-request auth through httpx's `auth=` hook. The model's base URL,
timeout, retries and headers still apply on top of it.

The client must come from the HTTP library the installed `anthropic` SDK is
built on: `httpx2` for `anthropic>=1`, `httpx` before that. Passing the other
one raises a `TypeError` from the SDK. Build it with
`anthropic.DefaultHttpxClient(...)`, which always matches the installed SDK
and keeps its default connection limits:

```python
import anthropic

model = ChatAnthropic(
    model="claude-sonnet-5-5",
    http_client=anthropic.DefaultHttpxClient(verify="/path/to/ca.pem"),
)
```

Only used for sync invocations; set `http_async_client` for async ones. The
model does not close it. Cannot be combined with `anthropic_proxy` (set the
proxy on the client instead) or with `client`.

### [http_async_client: Any | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/http_async_client)

HTTP client for async invocations, passed to the Anthropic SDK as is.

Same rules as `http_client`. Build it with
`anthropic.DefaultAsyncHttpxClient(...)`. Only used for async invocations; set
`http_client` for sync ones. Cannot be combined with `anthropic_proxy` or with
`async_client`.

### [client: Any | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/client)

Anthropic SDK client for sync invocations, used as is.

For when the HTTP layer isn't enough: another platform (`AnthropicBedrock`,
`AnthropicBedrockMantle`, `AnthropicVertex`, `AnthropicFoundry`), credentials
the SDK resolves itself, or a client shared with other code. Pass any client
with the `anthropic.Anthropic` interface.

The model sends every request through this client, so its own connection
settings do not apply: `api_key`, `base_url`, `default_headers`,
`default_request_timeout`, `max_retries` and `anthropic_proxy` are ignored,
as are the LangSmith gateway headers. Configure those on the client.

```python
from anthropic import AnthropicBedrock

model = ChatAnthropic(
    model="anthropic.claude-sonnet-5-5",
    client=AnthropicBedrock(aws_region="us-east-1"),
)
```

Only used for sync invocations; set `async_client` for async ones. The model
does not close it. Cannot be combined with `http_client`.

### [async_client: Any | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/async_client)

Anthropic SDK client for async invocations, used as is.

Same rules as `client`, for an `anthropic.AsyncAnthropic`-compatible client
such as `AsyncAnthropicBedrock`. Only used for async invocations; set `client`
for sync ones. Cannot be combined with `http_async_client`.

### [betas: list[str] | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/betas)

List of beta features to enable. If specified, invocations will be routed
through `client.beta.messages.create`.

Example: `#!python betas=["token-efficient-tools-2025-02-19"]`

### [model_kwargs: dict[str, Any]](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/model_kwargs)

### [streaming: bool](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/streaming)

Whether to use streaming or not.

### [stream_usage: bool](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/stream_usage)

Whether to include usage metadata in streaming output.

If `True`, additional message chunks will be generated during the stream including
usage metadata.

### [stream_chunk_timeout: float | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/stream_chunk_timeout)

Deadline in seconds for opening an async stream or waiting for an event.

The opening deadline includes SDK retries and backoff. Once open, the timer
runs only while waiting for the next event. Keepalive pings reset it so Claude
can keep thinking without sending text.

Defaults to 120 seconds. Set `LANGCHAIN_ANTHROPIC_STREAM_CHUNK_TIMEOUT_S`
to override the default or use `None` or `0` to disable the timeout. Negative
values fall back to the default with a warning. If the deadline expires,
raises `StreamChunkTimeoutError` and logs a warning. Sync streaming and
non-streaming calls are unchanged.

### [thinking: dict[str, Any] | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/thinking)

Parameters for Claude reasoning.

Examples:

* `#!python {"type": "enabled", "budget_tokens": 10_000}` (pre-4.7 models)
* `#!python {"type": "adaptive"}` (Opus 4.6+, Opus 5, Opus 5.5, Sonnet 5)
* `#!python {"type": "adaptive", "display": "summarized"}` (Opus 4.7+,
  Opus 5, Opus 5.5, Sonnet 5)
* `#!python {"type": "disabled"}` (Opus 5 and Sonnet 5, where adaptive
  thinking is on by default)

Claude Opus 4.7+, Opus 5, Opus 5.5, and Sonnet 5

`budget_tokens` is removed on these models — use `{"type": "adaptive"}`
with `output_config.effort` to control reasoning effort. The default
`display` is `"omitted"`; set it to `"summarized"` to receive
summarized reasoning in the response. On Opus 5, disabled thinking is
supported only at `"high"` effort or below. On Opus 5.5, thinking
can't be disabled; omit `thinking` and use `output_config.effort`.

### [output_config: dict[str, Any] | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/output_config)

Configuration options for the model's output.

Supports the following keys:

* `effort`: Controls how many tokens Claude uses when responding.
  One of `"max"`, `"xhigh"`, `"high"`, `"medium"`, or `"low"`.
* `format`: Structured output format configuration (typically set via
  `with_structured_output`).
* `task_budget`: Advisory token budget for an agentic loop (beta).
  E.g., `#!python {"type": "tokens", "total": 128_000}`.

Example:

```python
ChatAnthropic(
    model="claude-opus-4-7",
    output_config={
        "effort": "xhigh",
        "task_budget": {"type": "tokens", "total": 128_000},
    },
)
```

See Anthropic docs on
[extended output](https://platform.claude.com/docs/en/api/go/beta/messages/create) .

### [reasoning_effort: Literal['max', 'xhigh', 'high', 'medium', 'low'] | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/reasoning_effort)

Reasoning effort.

Configures `output_config.effort`. If `thinking` isn't set explicitly,
defaults it to `{"type": "adaptive", "display": "summarized"}`. Can also
be passed at call time (for example,
`model.invoke(..., reasoning_effort="high")`).

`effort` alias

`effort` is also accepted as an alias for this field, at both
construction and call time. If both `effort` and `reasoning_effort` are
set, `effort` wins (Pydantic's alias-resolution precedence).

Note

On most models, setting `reasoning_effort` to `'high'` produces exactly
the same behavior as omitting the parameter altogether. On Opus 5.5 the
default is `'medium'`.

Example: `reasoning_effort="medium"`

### [mcp_servers: list[dict[str, Any]] | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/mcp_servers)

List of MCP servers to use for the request.

Example: `#!python mcp_servers=[{"type": "url", "url": "https://mcp.example.com/mcp", "name": "example-mcp"}]`

### [context_management: dict[str, Any] | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/context_management)

Configuration for
[context management](https://platform.claude.com/docs/en/build-with-claude/context-editing) .

### [container: dict[str, Any] | str | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/container)

Code execution container for the request.

Either a container ID from a previous response, or a dict of container
parameters — notably
[skills](https://platform.claude.com/docs/en/build-with-claude/skills-guide)
to load into the container. Skills require a
[code execution](https://docs.langchain.com/oss/python/integrations/chat/anthropic#code-execution)
tool to be bound.

```python
model = ChatAnthropic(
    model="claude-opus-5",
    container={
        "skills": [{"type": "anthropic", "skill_id": "pptx", "version": "latest"}]
    },
).bind_tools([{"type": "code_execution_20260521", "name": "code_execution"}])
```

Can also be passed at call time, which overrides the value set here.

### [reuse_last_container: bool | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/reuse_last_container)

Automatically reuse container from most recent response (code execution).

When using the built-in
[code execution tool](https://docs.langchain.com/oss/python/integrations/chat/anthropic#code-execution) ,
model responses will include container metadata. Set `reuse_last_container=True`
to automatically reuse the container from the most recent response for subsequent
invocations.

### [inference_geo: str | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/inference_geo)

Controls where model inference runs. See Anthropic's
[data residency](https://platform.claude.com/docs/en/build-with-claude/data-residency)
docs for more information.

### [user_profile_id: str | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/user_profile_id)

User profile ID to attribute the request to.

Use when acting on behalf of a party other than your organization. Setting this
automatically enables the required `user-profiles` beta, routing the request
through `client.beta.messages.create`.

Can also be passed at call time, which overrides the value set here (for example,
`model.invoke(..., user_profile_id="uprof_...")`).

### [effort: Literal['max', 'xhigh', 'high', 'medium', 'low'] | None](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/effort)

Alias for `reasoning_effort`.

### [lc_secrets: dict[str, str]](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/lc_secrets)

Return a mapping of secret keys to environment variables.

## Methods

### [is_lc_serializable](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/is_lc_serializable)

Whether the class is serializable in langchain.

### [get_lc_namespace](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/get_lc_namespace)

Get the namespace of the LangChain object.

### [set_default_max_tokens](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/set_default_max_tokens)

Set default `max_tokens` from model profile with fallback.

### [build_extra](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/build_extra)

Build model kwargs.

### [bind_tools](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/bind_tools)

Bind tool-like objects to `ChatAnthropic`.

### [with_structured_output](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/with_structured_output)

Model wrapper that returns outputs formatted to match the given schema.

See the [LangChain docs](https://docs.langchain.com/oss/python/integrations/chat/anthropic#structured-output)
for more details and examples.

### [get_num_tokens_from_messages](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/get_num_tokens_from_messages)

Count tokens in a sequence of input messages.

This uses Anthropic's official [token counting API](https://platform.claude.com/docs/en/build-with-claude/token-counting) .

## Inherited from[BaseChatModel](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel) (langchain_core)

### Attributes

[rate_limiter](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/rate_limiter) [disable_streaming](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/disable_streaming) [require_finish_signal](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/require_finish_signal) [output_version](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/output_version) [profile](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/profile) [OutputType](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/OutputType)

### Methods

[invoke](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/invoke) [ainvoke](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/ainvoke) [stream](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/stream) [astream](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/astream) [stream_events](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/stream_events) [astream_events](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/astream_events) [generate](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/generate) [agenerate](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/agenerate) [generate_prompt](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/generate_prompt) [agenerate_prompt](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/agenerate_prompt) [dict](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/dict) [asdict](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/asdict) [bind](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/bind)

## Inherited from[BaseLanguageModel](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel) (langchain_core)

### Attributes

[cache](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/cache) [verbose](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/verbose) [callbacks](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/callbacks) [tags](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/tags) [metadata](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/metadata) [custom_get_token_ids](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/custom_get_token_ids) [InputType](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/InputType)

### Methods

[model_post_init](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/model_post_init) [set_verbose](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/set_verbose) [generate_prompt](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/generate_prompt) [agenerate_prompt](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/agenerate_prompt) [get_token_ids](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/get_token_ids) [get_num_tokens](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/get_num_tokens)

## Inherited from[RunnableSerializable](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSerializable) (langchain_core)

### Attributes

[name](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSerializable/name)

### Methods

[to_json](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSerializable/to_json) [configurable_fields](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSerializable/configurable_fields) [configurable_alternatives](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSerializable/configurable_alternatives)

## Inherited from[Serializable](https://reference.langchain.com/python/langchain-core/load/serializable/Serializable) (langchain_core)

### Attributes

[lc_attributes](https://reference.langchain.com/python/langchain-core/load/serializable/Serializable/lc_attributes)

### Methods

[lc_id](https://reference.langchain.com/python/langchain-core/load/serializable/Serializable/lc_id) [to_json](https://reference.langchain.com/python/langchain-core/load/serializable/Serializable/to_json) [to_json_not_implemented](https://reference.langchain.com/python/langchain-core/load/serializable/Serializable/to_json_not_implemented)

## Inherited from[Runnable](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable) (langchain_core)

### Attributes

[name](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/name) [InputType](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/InputType) [OutputType](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/OutputType) [input_schema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/input_schema) [output_schema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/output_schema) [config_specs](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/config_specs)

### Methods

[get_name](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_name) [get_input_schema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_input_schema) [get_input_jsonschema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_input_jsonschema) [get_output_schema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_output_schema) [get_output_jsonschema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_output_jsonschema) [config_schema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/config_schema) [get_config_jsonschema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_config_jsonschema) [get_graph](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_graph) [get_prompts](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_prompts) [pipe](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/pipe) [pick](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/pick) [assign](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/assign) [invoke](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/invoke) [ainvoke](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/ainvoke) [batch](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/batch) [batch_as_completed](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/batch_as_completed) [abatch](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/abatch) [abatch_as_completed](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/abatch_as_completed) [stream](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/stream) [astream](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/astream) [astream_log](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/astream_log) [astream_events](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/astream_events) [stream_events](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/stream_events) [transform](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/transform) [atransform](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/atransform) [bind](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/bind) [with_config](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/with_config) [with_listeners](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/with_listeners) [with_alisteners](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/with_alisteners) [with_types](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/with_types) [with_retry](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/with_retry) [map](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/map) [with_fallbacks](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/with_fallbacks) [as_tool](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/as_tool)

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/dd0d25c01c717ff027e29a4b0d34594896fce218/libs/partners/anthropic/langchain_anthropic/chat_models.py#L1363)

Version History

Source: [https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic)

---

## is_lc_serializable

> **Method** in `langchain_anthropic`

📖 [View in docs](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/is_lc_serializable)

Whether the class is serializable in langchain.

### Signature

```python
is_lc_serializable(
    cls,
) -> bool
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/dd0d25c01c717ff027e29a4b0d34594896fce218/libs/partners/anthropic/langchain_anthropic/chat_models.py#L1854)

---

## get_lc_namespace

> **Method** in `langchain_anthropic`

📖 [View in docs](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/get_lc_namespace)

Get the namespace of the LangChain object.

### Signature

```python
get_lc_namespace(
    cls,
) -> list[str]
```

### Returns

`list[str]`

`["langchain", "chat_models", "anthropic"]`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/dd0d25c01c717ff027e29a4b0d34594896fce218/libs/partners/anthropic/langchain_anthropic/chat_models.py#L1859)

---

## set_default_max_tokens

> **Method** in `langchain_anthropic`

📖 [View in docs](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/set_default_max_tokens)

Set default `max_tokens` from model profile with fallback.

### Signature

```python
set_default_max_tokens(
    cls,
    values: dict[str, Any],
) -> Any
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/dd0d25c01c717ff027e29a4b0d34594896fce218/libs/partners/anthropic/langchain_anthropic/chat_models.py#L1911)

---

## build_extra

> **Method** in `langchain_anthropic`

📖 [View in docs](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/build_extra)

Build model kwargs.

### Signature

```python
build_extra(
    cls,
    values: dict,
) -> Any
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/dd0d25c01c717ff027e29a4b0d34594896fce218/libs/partners/anthropic/langchain_anthropic/chat_models.py#L1929)

---

## bind_tools

> **Method** in `langchain_anthropic`

📖 [View in docs](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/bind_tools)

Bind tool-like objects to `ChatAnthropic`.

### Signature

```python
bind_tools(
    self,
    tools: Sequence[Mapping[str, Any] | type | Callable | BaseTool],
    *,
    tool_choice: dict[str, str] | str | None = None,
    parallel_tool_calls: bool | None = None,
    strict: bool | None = None,
    kwargs: Any = {},
) -> Runnable[LanguageModelInput, AIMessage]
```

### Description

**Example:**

```python
from langchain_anthropic import ChatAnthropic
from pydantic import BaseModel, Field

class GetWeather(BaseModel):
    '''Get the current weather in a given location'''

    location: str = Field(..., description="The city and state, e.g. San Francisco, CA")

class GetPrice(BaseModel):
    '''Get the price of a specific product.'''

    product: str = Field(..., description="The product to look up.")

model = ChatAnthropic(model="claude-sonnet-5-5")
model_with_tools = model.bind_tools([GetWeather, GetPrice])
model_with_tools.invoke(
    "What is the weather like in San Francisco",
)
# -> AIMessage(
#     content=[
#         {'type': 'thinking', 'thinking': '', 'signature': '...'},
#         {'type': 'tool_use', 'id': 'toolu_01SCgExKzQ7eqSkMHfygvYuu', 'name': 'GetWeather', 'input': {'location': 'San Francisco, CA'}}
#     ],
#     response_metadata={'id': 'msg_01GM3zQtoFv8jGQMW7abLnhi', 'model': 'claude-sonnet-5-5', 'stop_reason': 'tool_use', 'stop_sequence': None, 'usage': {'input_tokens': 487, 'output_tokens': 145}},
#     id='run-87b1331e-9251-4a68-acef-f0a018b639cc-0'
# )
```

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `tools` | `Sequence[Mapping[str, Any] \| type \| Callable \| BaseTool]` | Yes | A list of tool definitions to bind to this chat model.  Supports Anthropic format tool schemas and any tool definition handled by [`convert_to_openai_tool`][langchain_core.utils.function_calling.convert_to_openai_tool]. |
| `tool_choice` | `dict[str, str] \| str \| None` | No | Which tool to require the model to call. Options are:  - Name of the tool as a string or as dict `{"type": "tool", "name": "<<tool_name>>"}`: calls corresponding tool - `'auto'`, `{"type: "auto"}`, or `None`: automatically selects a tool (including no tool) - `'any'` or `{"type: "any"}`: force at least one tool to be called (default: `None`) |
| `parallel_tool_calls` | `bool \| None` | No | Set to `False` to disable parallel tool use.  Defaults to `None` (no specification, which allows parallel tool use).  !!! version-added "Added in `langchain-anthropic` 0.3.2" (default: `None`) |
| `strict` | `bool \| None` | No | If `True`, Claude's schema adherence is applied to tool calls.  See the [docs](https://docs.langchain.com/oss/python/integrations/chat/anthropic#strict-tool-use) for more info. (default: `None`) |
| `kwargs` | `Any` | No | Any additional parameters are passed directly to `bind`. (default: `{}`) |

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/dd0d25c01c717ff027e29a4b0d34594896fce218/libs/partners/anthropic/langchain_anthropic/chat_models.py#L3027)

---

## with_structured_output

> **Method** in `langchain_anthropic`

📖 [View in docs](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/with_structured_output)

Model wrapper that returns outputs formatted to match the given schema.

See the [LangChain docs](https://docs.langchain.com/oss/python/integrations/chat/anthropic#structured-output)
for more details and examples.

### Signature

```python
with_structured_output(
    self,
    schema: dict | type,
    *,
    include_raw: bool = False,
    method: Literal['function_calling', 'json_schema'] = 'function_calling',
    kwargs: Any = {},
) -> Runnable[LanguageModelInput, dict | BaseModel]
```

### Description

**Example:**

```python hl_lines="13"
from langchain_anthropic import ChatAnthropic
from pydantic import BaseModel, Field

model = ChatAnthropic(model="claude-sonnet-5-5")

class Movie(BaseModel):
    """A movie with details."""
    title: str = Field(..., description="The title of the movie")
    year: int = Field(..., description="The year the movie was released")
    director: str = Field(..., description="The director of the movie")
    rating: float = Field(..., description="The movie's rating out of 10")

model_with_structure = model.with_structured_output(Movie, method="json_schema")
response = model_with_structure.invoke("Provide details about the movie Inception")
print(response)
# -> Movie(title="Inception", year=2010, director="Christopher Nolan", rating=8.8)
```

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `schema` | `dict \| type` | Yes | The output schema. Can be passed in as:  - An Anthropic tool schema, - An OpenAI function/tool schema, - A JSON Schema, - A `TypedDict` class, - Or a Pydantic class.  If `schema` is a Pydantic class then the model output will be a Pydantic instance of that class, and the model-generated fields will be validated by the Pydantic class. Otherwise the model output will be a dict and will not be validated.  See `langchain_core.utils.function_calling.convert_to_openai_tool` for more on how to properly specify types and descriptions of schema fields when specifying a Pydantic or `TypedDict` class. |
| `include_raw` | `bool` | No |  If `False` then only the parsed structured output is returned.  If an error occurs during model output parsing it will be raised.  If `True` then both the raw model response (a `BaseMessage`) and the parsed model response will be returned.  If an error occurs during output parsing it will be caught and returned as well.  The final output is always a `dict` with keys `'raw'`, `'parsed'`, and `'parsing_error'`.  If the model refuses, `ModelRefusalError` is raised, or returned as `'parsing_error'` when `include_raw` is `True`. (default: `False`) |
| `method` | `Literal['function_calling', 'json_schema']` | No | The structured output method to use. Options are:  - `'function_calling'` (default): Use forced tool calling to get     structured output. When `thinking` is enabled, or on models     that don't support forced tool use (Claude Opus 5.5, Claude     Fable 5.1, Claude Sonnet 5.5), the tool call isn't forced,     and a missing tool call raises `OutputParserException`     (`ModelRefusalError` if the model refused). - `'json_schema'`: Use Claude's dedicated     [structured output](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)     feature. (default: `'function_calling'`) |
| `kwargs` | `Any` | No | Additional keyword arguments are ignored. (default: `{}`) |

### Returns

`Runnable[LanguageModelInput, dict | BaseModel]`

A `Runnable` that takes same inputs as a
`langchain_core.language_models.chat.BaseChatModel`.

If `include_raw` is `False` and `schema` is a Pydantic class, `Runnable`
outputs an instance of `schema` (i.e., a Pydantic object). Otherwise, if
`include_raw` is `False` then `Runnable` outputs a `dict`.

If `include_raw` is `True`, then `Runnable` outputs a `dict` with keys:

- `'raw'`: `BaseMessage`
- `'parsed'`: `None` if there was a parsing error, otherwise the type
    depends on the `schema` as described above.
- `'parsing_error'`: `BaseException | None`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/dd0d25c01c717ff027e29a4b0d34594896fce218/libs/partners/anthropic/langchain_anthropic/chat_models.py#L3232)

---

## get_num_tokens_from_messages

> **Method** in `langchain_anthropic`

📖 [View in docs](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/get_num_tokens_from_messages)

Count tokens in a sequence of input messages.

This uses Anthropic's official [token counting API](https://platform.claude.com/docs/en/build-with-claude/token-counting).

### Signature

```python
get_num_tokens_from_messages(
    self,
    messages: list[BaseMessage],
    tools: Sequence[dict[str, Any] | type | Callable | BaseTool] | None = None,
    kwargs: Any = {},
) -> int
```

### Description

???+ example "Basic usage"

    ```python
    from langchain_anthropic import ChatAnthropic
    from langchain_core.messages import HumanMessage, SystemMessage

    model = ChatAnthropic(model="claude-sonnet-5-5")

    messages = [
        SystemMessage(content="You are a scientist"),
        HumanMessage(content="Hello, Claude"),
    ]
    model.get_num_tokens_from_messages(messages)
    ```

    ```txt
    14
    ```

??? example "Pass tool schemas"

    ```python
    from langchain_anthropic import ChatAnthropic
    from langchain_core.messages import HumanMessage
    from langchain_core.tools import tool

    model = ChatAnthropic(model="claude-sonnet-5-5")

    @tool(parse_docstring=True)
    def get_weather(location: str) -> str:
        """Get the current weather in a given location

        Args:
            location: The city and state, e.g. San Francisco, CA
        """
        return "Sunny"

    messages = [
        HumanMessage(content="What's the weather like in San Francisco?"),
    ]
    model.get_num_tokens_from_messages(messages, tools=[get_weather])
    ```

    ```txt
    403
    ```

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `messages` | `list[BaseMessage]` | Yes | The message inputs to tokenize. |
| `tools` | `Sequence[dict[str, Any] \| type \| Callable \| BaseTool] \| None` | No | If provided, sequence of `dict`, `BaseModel`, function, or `BaseTool` objects to be converted to tool schemas. (default: `None`) |
| `kwargs` | `Any` | No | Additional keyword arguments are passed to the Anthropic `messages.count_tokens` method. (default: `{}`) |

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/dd0d25c01c717ff027e29a4b0d34594896fce218/libs/partners/anthropic/langchain_anthropic/chat_models.py#L3403)
