Classv1.8.11 (latest)●Since v1.3

# ChatOpenAI

Interface to OpenAI chat model APIs.

API scope

`ChatOpenAI` targets
[official OpenAI API specifications](https://github.com/openai/openai-openapi)
only. Non-standard response fields added by third-party providers (e.g.,
`reasoning_content`, `reasoning_details`) are **not** extracted or
preserved. If you are pointing `base_url` at a provider such as
OpenRouter, vLLM, or DeepSeek, use the corresponding provider-specific
LangChain package instead (e.g., `ChatDeepSeek`, `ChatOpenRouter`).

Setup

Install `langchain-openai` and set environment variable `OPENAI_API_KEY`.

```
pip install -U langchain-openai

# or using uv
uv add langchain-openai
```

Copy

```
export OPENAI_API_KEY="your-api-key"
```

Copy

Key init args — completion params

| Param | Type | Description |
| --- | --- | --- |
| `model` | `str` | Name of OpenAI model to use. |
| `temperature` | `float` | Sampling temperature. |
| `max_tokens` | `int | None` | Max number of tokens to generate. |
| `logprobs` | `bool | None` | Whether to return logprobs. |
| `stream_options` | `dict` | Configure streaming outputs, like whether to return token usage when streaming (`{"include_usage": True}`). |
| `use_responses_api` | `bool | None` | Whether to use the responses API. |

See full list of supported init args and their descriptions below.

Key init args — client params

| Param | Type | Description |
| --- | --- | --- |
| `timeout` | `float | Tuple[float, float] | Any | None` | Timeout for requests. |
| `max_retries` | `int | None` | Max number of retries. |
| `api_key` | `str | None` | OpenAI API key. If not passed in will be read from env var `OPENAI_API_KEY`. |
| `base_url` | `str | None` | Base URL for API requests. Only specify if using a proxy or service emulator. Falls back to env var `OPENAI_API_BASE`, then to `OPENAI_BASE_URL` (read by the underlying SDK client). |
| `organization` | `str | None` | OpenAI organization ID. If not passed in will be read from env var `OPENAI_ORG_ID`. |

See full list of supported init args and their descriptions below.

Instantiate

Create a model instance with desired params. For example:

```
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="...",
    temperature=0,
    max_tokens=None,
    timeout=None,
    max_retries=2,
    # api_key="...",
    # base_url="...",
    # organization="...",
    # other params...
)
```

Copy

See all available params below.

Preserved params

Any param which is not explicitly supported will be passed directly to
[`openai.OpenAI.chat.completions.create(...)`](https://platform.openai.com/docs/api-reference/chat/create)
every time to the model is invoked. For example:

```
from langchain_openai import ChatOpenAI
import openai

ChatOpenAI(..., frequency_penalty=0.2).invoke(...)

# Results in underlying API call of:

openai.OpenAI(..).chat.completions.create(..., frequency_penalty=0.2)

# Which is also equivalent to:

ChatOpenAI(...).invoke(..., frequency_penalty=0.2)
```

Copy

Invoke

Generate a response from the model:

```
messages = [
    (
        "system",
        "You are a helpful translator. Translate the user sentence to French.",
    ),
    ("human", "I love programming."),
]
model.invoke(messages)
```

Copy

Results in an `AIMessage` response:

```
AIMessage(
    content="J'adore la programmation.",
    response_metadata={
        "token_usage": {
            "completion_tokens": 5,
            "prompt_tokens": 31,
            "total_tokens": 36,
        },
        "model_name": "gpt-4.1-mini",
        "system_fingerprint": "fp_43dfabdef1",
        "finish_reason": "stop",
        "logprobs": None,
    },
    id="run-012cffe2-5d3d-424d-83b5-51c6d4a593d1-0",
    usage_metadata={"input_tokens": 31, "output_tokens": 5, "total_tokens": 36},
)
```

Copy

Stream

Stream a response from the model:

```
for chunk in model.stream(messages):
    print(chunk.text, end="")
```

Copy

Results in a sequence of `AIMessageChunk` objects with partial content:

```
AIMessageChunk(content="", id="run-9e1517e3-12bf-48f2-bb1b-2e824f7cd7b0")
AIMessageChunk(content="J", id="run-9e1517e3-12bf-48f2-bb1b-2e824f7cd7b0")
AIMessageChunk(content="'adore", id="run-9e1517e3-12bf-48f2-bb1b-2e824f7cd7b0")
AIMessageChunk(content=" la", id="run-9e1517e3-12bf-48f2-bb1b-2e824f7cd7b0")
AIMessageChunk(
    content=" programmation", id="run-9e1517e3-12bf-48f2-bb1b-2e824f7cd7b0"
)
AIMessageChunk(content=".", id="run-9e1517e3-12bf-48f2-bb1b-2e824f7cd7b0")
AIMessageChunk(
    content="",
    response_metadata={"finish_reason": "stop"},
    id="run-9e1517e3-12bf-48f2-bb1b-2e824f7cd7b0",
)
```

Copy

To collect the full message, you can concatenate the chunks:

```
stream = model.stream(messages)
full = next(stream)
for chunk in stream:
    full += chunk
```

Copy

```
full = AIMessageChunk(
    content="J'adore la programmation.",
    response_metadata={"finish_reason": "stop"},
    id="run-bf917526-7f58-4683-84f7-36a6b671d140",
)
```

Copy

Async

Asynchronous equivalents of `invoke`, `stream`, and `batch` are also available:

```
# Invoke
await model.ainvoke(messages)

# Stream
async for chunk in (await model.astream(messages))

# Batch
await model.abatch([messages])
```

Copy

Results in an `AIMessage` response:

```
AIMessage(
    content="J'adore la programmation.",
    response_metadata={
        "token_usage": {
            "completion_tokens": 5,
            "prompt_tokens": 31,
            "total_tokens": 36,
        },
        "model_name": "gpt-4.1-mini",
        "system_fingerprint": "fp_43dfabdef1",
        "finish_reason": "stop",
        "logprobs": None,
    },
    id="run-012cffe2-5d3d-424d-83b5-51c6d4a593d1-0",
    usage_metadata={
        "input_tokens": 31,
        "output_tokens": 5,
        "total_tokens": 36,
    },
)
```

Copy

For batched calls, results in a `list[AIMessage]`.

Tool calling

```
from pydantic import BaseModel, Field

class GetWeather(BaseModel):
    '''Get the current weather in a given location'''

    location: str = Field(
        ..., description="The city and state, e.g. San Francisco, CA"
    )

class GetPopulation(BaseModel):
    '''Get the current population in a given location'''

    location: str = Field(
        ..., description="The city and state, e.g. San Francisco, CA"
    )

model_with_tools = model.bind_tools(
    [GetWeather, GetPopulation]
    # strict = True  # Enforce tool args schema is respected
)
ai_msg = model_with_tools.invoke(
    "Which city is hotter today and which is bigger: LA or NY?"
)
ai_msg.tool_calls
```

Copy

```
[
    {
        "name": "GetWeather",
        "args": {"location": "Los Angeles, CA"},
        "id": "call_6XswGD5Pqk8Tt5atYr7tfenU",
    },
    {
        "name": "GetWeather",
        "args": {"location": "New York, NY"},
        "id": "call_ZVL15vA8Y7kXqOy3dtmQgeCi",
    },
    {
        "name": "GetPopulation",
        "args": {"location": "Los Angeles, CA"},
        "id": "call_49CFW8zqC9W7mh7hbMLSIrXw",
    },
    {
        "name": "GetPopulation",
        "args": {"location": "New York, NY"},
        "id": "call_6ghfKxV264jEfe1mRIkS3PE7",
    },
]
```

Copy

Parallel tool calls

[`openai >= 1.32`](https://pypi.org/project/openai/) supports a
`parallel_tool_calls` parameter that defaults to `True`. This parameter can
be set to `False` to disable parallel tool calls:

```
ai_msg = model_with_tools.invoke(
    "What is the weather in LA and NY?", parallel_tool_calls=False
)
ai_msg.tool_calls
```

Copy

```
[
    {
        "name": "GetWeather",
        "args": {"location": "Los Angeles, CA"},
        "id": "call_4OoY0ZR99iEvC7fevsH8Uhtz",
    }
]
```

Copy

Like other runtime parameters, `parallel_tool_calls` can be bound to a model
using `model.bind(parallel_tool_calls=False)` or during instantiation by
setting `model_kwargs`.

See `bind_tools` for more.

Mid-conversation tool additions

```
from langchain_core.messages import HumanMessage, SystemMessage
from langchain_openai import ChatOpenAI

model = ChatOpenAI(model="gpt-6-astra", use_responses_api=True)
model.invoke(
    [
        HumanMessage("What time is it?"),
        SystemMessage(
            [
                {
                    "type": "additional_tools",
                    "role": "developer",
                    "tools": [
                        {
                            "type": "function",
                            "name": "get_time",
                            "description": "Get the current time.",
                            "parameters": {
                                "type": "object",
                                "properties": {},
                            },
                        }
                    ],
                }
            ]
        ),
    ]
)
```

Copy

Built-in (server-side) tools

You can access [built-in tools](https://platform.openai.com/docs/guides/tools?api-mode=responses)
supported by the OpenAI Responses API. See [LangChain docs](https://docs.langchain.com/oss/python/integrations/chat/openai#responses-api)
for more detail.

```
from langchain_openai import ChatOpenAI

model = ChatOpenAI(model="...", output_version="responses/v1")

tool = {"type": "web_search"}
model_with_tools = model.bind_tools([tool])

response = model_with_tools.invoke("What was a positive news story from today?")
response.content
```

Copy

```
[
    {
        "type": "text",
        "text": "Today, a heartwarming story emerged from ...",
        "annotations": [
            {
                "end_index": 778,
                "start_index": 682,
                "title": "Title of story",
                "type": "url_citation",
                "url": "<url of story>",
            }
        ],
    }
]
```

Copy

Added in `langchain-openai` 0.3.26: Updated `AIMessage` format

[`langchain-openai >= 0.3.26`](https://pypi.org/project/langchain-openai/#history)
allows users to opt-in to an updated `AIMessage` format when using the
Responses API. Setting `ChatOpenAI(..., output_version="responses/v1")` will
format output from reasoning summaries, built-in tool invocations, and other
response items into the message's `content` field, rather than
`additional_kwargs`. We recommend this format for new applications.

Managing conversation state

OpenAI's Responses API supports management of [conversation state](https://platform.openai.com/docs/guides/conversation-state?api-mode=responses).
Passing in response IDs from previous messages will continue a conversational
thread.

```
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="...",
    use_responses_api=True,
    output_version="responses/v1",
)
response = model.invoke("Hi, I'm Bob.")
response.text
```

Copy

```
"Hi Bob! How can I assist you today?"
```

Copy

```
second_response = model.invoke(
    "What is my name?",
    previous_response_id=response.response_metadata["id"],
)
second_response.text
```

Copy

```
"Your name is Bob. How can I help you today, Bob?"
```

Copy

Added in `langchain-openai` 0.3.26

You can also initialize `ChatOpenAI` with `use_previous_response_id`.
Input messages up to the most recent response will then be dropped from request
payloads, and `previous_response_id` will be set using the ID of the most
recent response.

```
model = ChatOpenAI(model="...", use_previous_response_id=True)
```

Copy

OpenAI-compatible endpoints

Some OpenAI-compatible providers/proxies may not support forwarding
reasoning blocks in request history. If you see request-format
errors while using reasoning + Responses API, prefer
`use_previous_response_id=True` (so the server keeps
conversation state).

Reasoning output

OpenAI's Responses API supports [reasoning models](https://platform.openai.com/docs/guides/reasoning?api-mode=responses)
that expose a summary of internal reasoning processes.

```
from langchain_openai import ChatOpenAI

reasoning = {
    "effort": "medium",  # 'low', 'medium', or 'high'
    "summary": "auto",  # 'detailed', 'auto', or None
}

model = ChatOpenAI(
    model="...", reasoning=reasoning, output_version="responses/v1"
)
response = model.invoke("What is 3^3?")

# Response text
print(f"Output: {response.text}")

# Reasoning summaries
for block in response.content:
    if block["type"] == "reasoning":
        for summary in block["summary"]:
            print(summary["text"])
```

Copy

```
Output: 3³ = 27
Reasoning: The user wants to know...
```

Copy

Added in `langchain-openai` 0.3.26: Updated `AIMessage` format

[`langchain-openai >= 0.3.26`](https://pypi.org/project/langchain-openai/#history)
allows users to opt-in to an updated `AIMessage` format when using the
Responses API. Setting `ChatOpenAI(..., output_version="responses/v1")` will
format output from reasoning summaries, built-in tool invocations, and other
response items into the message's `content` field, rather than
`additional_kwargs`. We recommend this format for new applications.

Troubleshooting with non-OpenAI backends

When using a non-OpenAI endpoint via `base_url`, request handling for
reasoning history can differ. If agent loops fail after tool calls, use:
`ChatOpenAI(..., use_responses_api=True, use_previous_response_id=True)`.

Structured output

```
from pydantic import BaseModel, Field

class Joke(BaseModel):
    '''Joke to tell user.'''

    setup: str = Field(description="The setup of the joke")
    punchline: str = Field(description="The punchline to the joke")
    rating: int | None = Field(
        description="How funny the joke is, from 1 to 10"
    )

structured_model = model.with_structured_output(Joke)
structured_model.invoke("Tell me a joke about cats")
```

Copy

```
Joke(
    setup="Why was the cat sitting on the computer?",
    punchline="To keep an eye on the mouse!",
    rating=None,
)
```

Copy

See `with_structured_output` for more info.

JSON mode

```
json_model = model.bind(response_format={"type": "json_object"})
ai_msg = json_model.invoke(
    "Return a JSON object with key 'random_ints' and a value of 10 random ints in [0-99]"
)
ai_msg.content
```

Copy

```
'\\n{\\n  "random_ints": [23, 87, 45, 12, 78, 34, 56, 90, 11, 67]\\n}'
```

Copy

Image input

```
import base64
import httpx
from langchain.messages import HumanMessage

image_url = "https://upload.wikimedia.org/wikipedia/commons/thumb/d/dd/Gfp-wisconsin-madison-the-nature-boardwalk.jpg/2560px-Gfp-wisconsin-madison-the-nature-boardwalk.jpg"
image_data = base64.b64encode(httpx.get(image_url).content).decode("utf-8")
message = HumanMessage(
    content=[
        {"type": "text", "text": "describe the weather in this image"},
        {
            "type": "image_url",
            "image_url": {"url": f"data:image/jpeg;base64,{image_data}"},
        },
    ]
)

ai_msg = model.invoke([message])
ai_msg.content
```

Copy

```
"The weather in the image appears to be clear and pleasant. The sky is mostly blue with scattered, light clouds, suggesting a sunny day with minimal cloud cover. There is no indication of rain or strong winds, and the overall scene looks bright and calm. The lush green grass and clear visibility further indicate good weather conditions."
```

Copy

Token usage

```
ai_msg = model.invoke(messages)
ai_msg.usage_metadata

```txt
{"input_tokens": 28, "output_tokens": 5, "total_tokens": 33}
```

Copy

When streaming, set the `stream_usage` kwarg:

```
stream = model.stream(messages, stream_usage=True)
full = next(stream)
for chunk in stream:
    full += chunk
full.usage_metadata
```

Copy

```
{"input_tokens": 28, "output_tokens": 5, "total_tokens": 33}
```

Copy

Logprobs

```
logprobs_model = model.bind(logprobs=True)
ai_msg = logprobs_model.invoke(messages)
ai_msg.response_metadata["logprobs"]
```

Copy

```
{
    "content": [
        {
            "token": "J",
            "bytes": [74],
            "logprob": -4.9617593e-06,
            "top_logprobs": [],
        },
        {
            "token": "'adore",
            "bytes": [39, 97, 100, 111, 114, 101],
            "logprob": -0.25202933,
            "top_logprobs": [],
        },
        {
            "token": " la",
            "bytes": [32, 108, 97],
            "logprob": -0.20141791,
            "top_logprobs": [],
        },
        {
            "token": " programmation",
            "bytes": [
                32,
                112,
                114,
                111,
                103,
                114,
                97,
                109,
                109,
                97,
                116,
                105,
                111,
                110,
            ],
            "logprob": -1.9361265e-07,
            "top_logprobs": [],
        },
        {
            "token": ".",
            "bytes": [46],
            "logprob": -1.2233183e-05,
            "top_logprobs": [],
        },
    ]
}
```

Copy

Response metadata

```
ai_msg = model.invoke(messages)
ai_msg.response_metadata
```

Copy

```
{
    "token_usage": {
        "completion_tokens": 5,
        "prompt_tokens": 28,
        "total_tokens": 33,
    },
    "model_name": "gpt-4.1-mini",
    "system_fingerprint": "fp_319be4768e",
    "finish_reason": "stop",
    "logprobs": None,
}
```

Copy

Flex processing

OpenAI offers a variety of [service tiers](https://platform.openai.com/docs/guides/flex-processing?api-mode=responses).
The "flex" tier offers cheaper pricing for requests, with the trade-off that
responses may take longer and resources might not always be available.
This approach is best suited for non-critical tasks, including model testing,
data enhancement, or jobs that can be run asynchronously.

To use it, initialize the model with `service_tier="flex"`:

```
from langchain_openai import ChatOpenAI

model = ChatOpenAI(model="...", service_tier="flex")
```

Copy

Note that this is a beta feature that is only available for a subset of models.
See OpenAI [flex processing docs](https://platform.openai.com/docs/guides/flex-processing?api-mode=responses)
for more detail.

OpenAI-compatible APIs

`ChatOpenAI` can be used with OpenAI-compatible APIs like
[LM Studio](https://lmstudio.ai/), [vLLM](https://github.com/vllm-project/vllm),
[Ollama](https://ollama.com/), and others.

To use custom parameters specific to these providers, use the `extra_body` parameter.

LM Studio example with TTL (auto-eviction)

```
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    base_url="http://localhost:1234/v1",
    api_key="lm-studio",  # Can be any string
    model="mlx-community/QwQ-32B-4bit",
    temperature=0,
    extra_body={
        "ttl": 300
    },  # Auto-evict model after 5 minutes of inactivity
)
```

Copy

vLLM example with custom parameters

```
model = ChatOpenAI(
    base_url="http://localhost:8000/v1",
    api_key="EMPTY",
    model="meta-llama/Llama-2-7b-chat-hf",
    extra_body={"use_beam_search": True, "best_of": 4},
)
```

Copy

Model name can trigger Responses API routing

The choice between the Chat Completions API (`/v1/chat/completions`)
and the Responses API (`/v1/responses`) is inferred in part from the
model name, independent of `base_url`.

`use_responses_api` should generally be set explicitly to avoid ambiguity,
especially when using OpenAI-compatible providers:

```
model = ChatOpenAI(
    base_url="http://localhost:8000/v1",
    api_key="EMPTY",
    model="codex-7b-instruct",
    use_responses_api=False,
)
```

Copy

`model_kwargs` vs `extra_body`

Use the correct parameter for different types of API arguments:

**Use `model_kwargs` for:**

* Standard OpenAI API parameters not explicitly defined as class parameters
* Parameters that should be flattened into the top-level request payload
* Examples: `max_completion_tokens`, `stream_options`, `modalities`, `audio`

```
# Standard OpenAI parameters
model = ChatOpenAI(
    model="...",
    model_kwargs={
        "stream_options": {"include_usage": True},
        "max_completion_tokens": 300,
        "modalities": ["text", "audio"],
        "audio": {"voice": "alloy", "format": "wav"},
    },
)
```

Copy

**Use `extra_body` for:**

* Custom parameters specific to OpenAI-compatible providers (vLLM, LM Studio,
  OpenRouter, etc.)
* Parameters that need to be nested under `extra_body` in the request
* Any non-standard OpenAI API parameters

```
# Custom provider parameters
model = ChatOpenAI(
    base_url="http://localhost:8000/v1",
    model="custom-model",
    extra_body={
        "use_beam_search": True,  # vLLM parameter
        "best_of": 4,  # vLLM parameter
        "ttl": 300,  # LM Studio parameter
    },
)
```

Copy

**Key Differences:**

* `model_kwargs`: Parameters are **merged into top-level** request payload
* `extra_body`: Parameters are **nested under `extra_body`** key in request

Warning

Always use `extra_body` for custom parameters, **not** `model_kwargs`.
Using `model_kwargs` for non-OpenAI parameters will cause API errors.

Prompt caching optimization

OpenAI prompt caching is automatic for eligible prompts. For high-volume
applications with repetitive prompts, use `prompt_cache_key`
per invocation to improve cache hit rates and reduce costs:

```
model = ChatOpenAI(model="...")

response = model.invoke(
    messages,
    prompt_cache_key="example-key-a",  # Routes to same machine for cache hits
)

customer_response = model.invoke(messages, prompt_cache_key="example-key-b")
support_response = model.invoke(messages, prompt_cache_key="example-key-c")

# Dynamic cache keys based on context
cache_key = f"example-key-{dynamic_suffix}"
response = model.invoke(messages, prompt_cache_key=cache_key)
```

Copy

The default `"implicit"` mode keeps OpenAI's automatic breakpoint and
also uses explicit breakpoints. The `"explicit"` mode uses only the
breakpoints you provide.

For models that support explicit cache breakpoints, pass
request-level cache options and mark supported content blocks
with `prompt_cache_breakpoint`:

```
model = ChatOpenAI(model="gpt-5.6-sol")
response = model.invoke(
    [
        {
            "role": "system",
            "content": [
                {
                    "type": "text",
                    "text": "Stable instructions and examples...",
                    "prompt_cache_breakpoint": {"mode": "explicit"},
                }
            ],
        },
        {"role": "user", "content": "Current request"},
    ],
    prompt_cache_key="tenant:acme:support-v1",
    prompt_cache_options={"mode": "explicit", "ttl": "30m"},
)
```

Copy

Set `prompt_cache_options` per invocation, as above, or persist it on
the model:

```
model = ChatOpenAI(
    model="gpt-5.6-sol",
    prompt_cache_options={"mode": "explicit", "ttl": "30m"},
)
```

Copy

`prompt_cache_options["mode"]` can be `"implicit"` or `"explicit"`.
OpenAI limits how many breakpoints can write to the cache in a single
request. In `"implicit"` mode, the implicit breakpoint on the latest
message uses one write slot, so up to three explicit breakpoints can
write. In `"explicit"` mode, up to four explicit breakpoints can write.
For reads, OpenAI considers up to the latest 50 breakpoints.

For models before the GPT-5.6 family that support legacy prompt cache
retention, pass `prompt_cache_retention`. See OpenAI's
[prompt caching docs](https://platform.openai.com/docs/guides/prompt-caching)
for the current model support list and retention semantics.

```
response = model.invoke(messages, prompt_cache_retention="24h")
```

Copy

Cache keys help ensure requests with the same prompt prefix are routed
to machines with existing cache, providing cost reduction and
latency improvement on cached tokens. Cache reads are available as
`response.usage_metadata["input_token_details"]["cache_read"]`; cache
writes are available as `"cache_creation"` when the OpenAI response
includes `cache_write_tokens`. On the `"priority"` and `"flex"`
service tiers these keys are prefixed with the tier name
(e.g. `"priority_cache_read"`).

```
ChatOpenAI()
```

## Bases

`BaseChatOpenAI`

## Used in Docs

* [Build a SQL assistant with on-demand skills](https://docs.langchain.com/oss/python/langchain/multi-agent/skills-sql-assistant)
* [Custom workflow](https://docs.langchain.com/oss/python/langchain/multi-agent/custom-workflow)
* [How to filter experiments in the UI](https://docs.langchain.com/langsmith/filter-experiments-ui)
* [Manage prompts programmatically](https://docs.langchain.com/langsmith/manage-prompts-programmatically)
* [MODEL_AUTHENTICATION](https://docs.langchain.com/oss/python/langchain/errors/MODEL_AUTHENTICATION)

+15 more(28 more not shown)

## Attributes

attribute

max_tokens: int | None

Maximum number of tokens to generate.

attribute

lc_secrets: dict[str, str]

Mapping of secret environment variables.

attribute

lc_attributes: dict[str, Any]

Get the attributes of the langchain object.

## Methods

method

get_lc_namespace

Get the namespace of the LangChain object.

method

is_lc_serializable

Return whether this model can be serialized by LangChain.

method

with_structured_output

Model wrapper that returns outputs formatted to match the given schema.

## Inherited from[BaseChatOpenAI](https://reference.langchain.com/python/langchain-openai/chat_models/base/BaseChatOpenAI)

### Attributes

[Aclient: Any](https://reference.langchain.com/python/langchain-openai/chat_models/base/BaseChatOpenAI/client)[Aasync_client: Any](https://reference.langchain.com/python/langchain-openai/chat_models/base/BaseChatOpenAI/async_client)[Aroot_client: Any](https://reference.langchain.com/python/langchain-openai/chat_models/base/BaseChatOpenAI/root_client)[Aroot_async_client: Any](https://reference.langchain.com/python/langchain-openai/chat_models/base/BaseChatOpenAI/root_async_client)

Amodel_name: str

—

Model name to use.

Atemperature: float | None

—

What sampling temperature to use.

Amodel_kwargs: dict[str, Any]

—

Holds any model parameters valid for `create` call not explicitly specified.

Aopenai_api_key: SecretStr | Callable[[], str] | Callable[[], Awaitable[str]] | None

—

API key to use.

Aopenai_api_base: str | None

—

Base URL path for API requests, leave blank if not using a proxy or service emulator.

Aopenai_organization: str | None

—

Automatically inferred from env var `OPENAI_ORG_ID` if not provided.

[Aopenai_proxy: str | None](https://reference.langchain.com/python/langchain-openai/chat_models/base/BaseChatOpenAI/openai_proxy)

Arequest_timeout: float | tuple[float, float] | Any | None

—

Timeout for requests to OpenAI completion API.

Astream_usage: bool | None

—

Whether to include usage metadata in streaming output.

Amax_retries: int | None

—

Maximum number of retries to make when generating.

Apresence_penalty: float | None

—

Penalizes repeated tokens.

Afrequency_penalty: float | None

—

Penalizes repeated tokens according to frequency.

Aseed: int | None

—

Seed for generation

Alogprobs: bool | None

—

Whether to return logprobs.

Atop_logprobs: int | None

—

Number of most likely tokens to return at each token position, each with an

Alogit_bias: dict[int, int] | None

—

Modify the likelihood of specified tokens appearing in the completion.

Astreaming: bool

—

Whether to stream the results or not.

An: int | None

—

Number of chat completions to generate for each prompt.

Atop_p: float | None

—

Total probability mass of tokens to consider at each step.

Areasoning_effort: str | None

—

Constrains effort on reasoning for reasoning models.

Areasoning: dict[str, Any] | None

—

Reasoning parameters for reasoning models. None disables reasoning.

Averbosity: str | None

—

Controls the verbosity level of responses for reasoning models.

Atiktoken_model_name: str | None

—

The model name to pass to tiktoken when using this class.

[Adefault_headers: Mapping[str, str] | None](https://reference.langchain.com/python/langchain-openai/chat_models/base/BaseChatOpenAI/default_headers)[Adefault_query: Mapping[str, object] | None](https://reference.langchain.com/python/langchain-openai/chat_models/base/BaseChatOpenAI/default_query)

Ahttp_client: Any | None

—

Optional `httpx.Client`.

Ahttp_async_client: Any | None

—

Optional `httpx.AsyncClient`.

Ahttp_socket_options: Sequence[tuple[int, int, int]] | None

—

TCP socket options applied to the httpx transports built by this instance.

Astream_chunk_timeout: float | None

—

Per-chunk wall-clock timeout (seconds) on async streaming responses.

Astop: list[str] | str | None

—

Default stop sequences.

Aextra_body: Mapping[str, Any] | None

—

Optional additional JSON properties to include in the request parameters

Ainclude_response_headers: bool

—

Whether to include response headers in the output message `response_metadata`.

Adisabled_params: dict[str, Any] | None

—

Parameters of the OpenAI client or `chat.completions` endpoint that should be

Acontext_management: list[dict[str, Any]] | None

—

Configuration for

Ainclude: list[str] | None

—

Additional fields to include in generations from Responses API.

Aprompt_cache_options: dict[str, Any] | None

—

Options controlling OpenAI prompt cache behavior.

Aservice_tier: str | None

—

Latency tier for request.

Astore: bool | None

—

If `True`, OpenAI may store response data for future use.

Atruncation: str | None

—

Truncation strategy (Responses API).

Ause_previous_response_id: bool

—

If `True`, always pass `previous_response_id` using the ID of the most recent

Ause_responses_api: bool | None

—

Whether to use the Responses API instead of the Chat API.

Aoutput_version: str | None

—

Version of `AIMessage` output format to use.

[Amodel_config](https://reference.langchain.com/python/langchain-openai/chat_models/base/BaseChatOpenAI/model_config)

Amodel: str

—

Same as model_name.

### Methods

Mbuild_extra

—

Build extra kwargs from additional params that were passed in.

Mvalidate_temperature

—

Validate temperature parameter for different models.

Mvalidate_environment

—

Validate that api key and python package exists in environment.

Mget_token_ids

—

Get the tokens present in the text with tiktoken package.

Mget_num_tokens_from_messages

—

Calculate num tokens for supported OpenAI chat models.

Mbind_tools

—

Bind tool-like objects to this chat model.

## Inherited from[BaseChatModel](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel)(langchain_core)

### Attributes

[Arate_limiter](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/rate_limiter)[Adisable_streaming](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/disable_streaming)[Arequire_finish_signal](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/require_finish_signal)[Aoutput_version](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/output_version)[Aprofile](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/profile)[Amodel_config](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/model_config)[AOutputType](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/OutputType)

### Methods

[Minvoke](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/invoke)[Mainvoke](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/ainvoke)[Mstream](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/stream)[Mastream](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/astream)[Mstream_events](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/stream_events)[Mastream_events](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/astream_events)[Mgenerate](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/generate)[Magenerate](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/agenerate)[Mgenerate_prompt](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/generate_prompt)[Magenerate_prompt](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/agenerate_prompt)[Mdict](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/dict)[Masdict](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/asdict)[Mbind](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/bind)[Mbind_tools](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/bind_tools)

## Inherited from[BaseLanguageModel](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel)(langchain_core)

### Attributes

[Acache](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/cache)[Averbose](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/verbose)[Acallbacks](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/callbacks)[Atags](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/tags)[Ametadata](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/metadata)[Acustom_get_token_ids](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/custom_get_token_ids)[Amodel_config](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/model_config)[AInputType](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/InputType)

### Methods

[Mmodel_post_init](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/model_post_init)[Mset_verbose](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/set_verbose)[Mgenerate_prompt](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/generate_prompt)[Magenerate_prompt](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/agenerate_prompt)[Mget_token_ids](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/get_token_ids)[Mget_num_tokens](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/get_num_tokens)[Mget_num_tokens_from_messages](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/get_num_tokens_from_messages)

## Inherited from[RunnableSerializable](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSerializable)(langchain_core)

### Attributes

[Aname](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSerializable/name)[Amodel_config](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSerializable/model_config)

### Methods

[Mto_json](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSerializable/to_json)[Mconfigurable_fields](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSerializable/configurable_fields)[Mconfigurable_alternatives](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSerializable/configurable_alternatives)

## Inherited from[Serializable](https://reference.langchain.com/python/langchain-core/load/serializable/Serializable)(langchain_core)

### Attributes

[Amodel_config](https://reference.langchain.com/python/langchain-core/load/serializable/Serializable/model_config)

### Methods

[Mlc_id](https://reference.langchain.com/python/langchain-core/load/serializable/Serializable/lc_id)[Mto_json](https://reference.langchain.com/python/langchain-core/load/serializable/Serializable/to_json)[Mto_json_not_implemented](https://reference.langchain.com/python/langchain-core/load/serializable/Serializable/to_json_not_implemented)

## Inherited from[Runnable](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable)(langchain_core)

### Attributes

[Aname](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/name)[AInputType](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/InputType)[AOutputType](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/OutputType)[Ainput_schema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/input_schema)[Aoutput_schema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/output_schema)[Aconfig_specs](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/config_specs)

### Methods

[Mget_name](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_name)[Mget_input_schema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_input_schema)[Mget_input_jsonschema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_input_jsonschema)[Mget_output_schema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_output_schema)[Mget_output_jsonschema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_output_jsonschema)[Mconfig_schema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/config_schema)[Mget_config_jsonschema](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_config_jsonschema)[Mget_graph](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_graph)[Mget_prompts](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/get_prompts)[Mpipe](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/pipe)[Mpick](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/pick)[Massign](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/assign)[Minvoke](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/invoke)[Mainvoke](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/ainvoke)[Mbatch](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/batch)[Mbatch_as_completed](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/batch_as_completed)[Mabatch](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/abatch)[Mabatch_as_completed](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/abatch_as_completed)[Mstream](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/stream)[Mastream](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/astream)[Mastream_log](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/astream_log)[Mastream_events](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/astream_events)[Mstream_events](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/stream_events)[Mtransform](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/transform)[Matransform](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/atransform)[Mbind](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/bind)[Mwith_config](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/with_config)[Mwith_listeners](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/with_listeners)[Mwith_alisteners](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/with_alisteners)[Mwith_types](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/with_types)[Mwith_retry](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/with_retry)[Mmap](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/map)[Mwith_fallbacks](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/with_fallbacks)[Mas_tool](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/as_tool)

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/b445d57f8171af0d5206035bc8ed8033009c39ae/libs/partners/openai/langchain_openai/chat_models/base.py#L3092)

Version History
