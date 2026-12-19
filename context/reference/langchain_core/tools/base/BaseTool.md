Classv1.9.5 (latest)●Since v0.2

# BaseTool

Base class for all LangChain tools.

This abstract class defines the interface that all LangChain tools must implement.

Tools are components that can be called by agents to perform specific actions.

```
BaseTool(
    self,
    kwargs: Any = {},
)
```

## Bases

`RunnableSerializable[str | dict[str, Any] | ToolCall, Any]`

## Used in Docs

* [Prebuilt middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in)

## Constructors

constructor

__init__

| Name | Type |
| --- | --- |
| kwargs | [Any](https://docs.python.org/3/library/typing.html#typing.Any) |

## Attributes

attribute

name: str

The unique name of the tool that clearly communicates its purpose.

attribute

description: str

Used to tell the model how/when/why to use the tool.

You can provide few-shot examples as a part of the description.

attribute

args_schema: Annotated[ArgsSchema | None, SkipValidation()]

Pydantic model class to validate and parse the tool's input arguments.

Args schema should be either:

* A subclass of `pydantic.BaseModel`.
* A subclass of `pydantic.v1.BaseModel` if accessing v1 namespace in pydantic 2
* A JSON schema dict

attribute

return_direct: bool

Whether to return the tool's output directly.

Setting this to `True` means that after the tool is called, the `AgentExecutor` will
stop looping.

attribute

verbose: bool

Whether to log the tool's progress.

attribute

callbacks: Callbacks

Callbacks to be called during tool execution.

attribute

tags: list[str] | None

Optional list of tags associated with the tool.

These tags will be associated with each call to this tool,
and passed as arguments to the handlers defined in `callbacks`.

You can use these to, e.g., identify a specific instance of a tool with its use
case.

attribute

metadata: dict[str, Any] | None

Optional metadata associated with the tool.

This metadata will be associated with each call to this tool,
and passed as arguments to the handlers defined in `callbacks`.

You can use these to, e.g., identify a specific instance of a tool with its usecase.

attribute

handle_tool_error: bool | str | Callable[[ToolException], ToolExceptionHandlerOutput] | None

Handle `ToolException` raised by tool execution.

If `False`, the exception is re-raised. If `True`, the exception message is
returned as tool output. If a string is passed, that string is returned
as tool output. If a callable is passed, it receives the exception and
its return value is used as the tool output.

Callable handlers may return either a string or a list of message
content blocks. If the tool was invoked with a `tool_call_id`, the handled
content is wrapped in a `ToolMessage` with `status="error"`.

attribute

handle_validation_error: bool | str | Callable[[ValidationError | ValidationErrorV1], str] | None

Handle the content of the `ValidationError` thrown.

attribute

response_format: Literal['content', 'content_and_artifact']

The tool response format.

If `'content'` then the output of the tool is interpreted as the contents of a
`ToolMessage`. If `'content_and_artifact'` then the output is expected to be a
two-tuple corresponding to the `(content, artifact)` of a `ToolMessage`.

attribute

extras: dict[str, Any] | None

Optional provider-specific extra fields for the tool.

This is used to pass provider-specific configuration that doesn't fit into
standard tool fields.

attribute

model_config

attribute

is_single_input: bool

Check if the tool accepts only a single input argument.

attribute

args: dict[str, Any]

Get the tool's input arguments schema.

attribute

tool_call_schema: ArgsSchema

Get the schema for tool calls, excluding injected arguments.

## Methods

method

model_copy

Copy the tool, clearing the schema memo if `update` affects it.

`model_copy` writes `update` directly to the copy's `__dict__` without
going through `__setattr__`, and private attributes (including the
memo) carry over to the copy, so the memo is cleared here when the
update touches one of the fields the schema is built from.

method

get_input_schema

The tool's input schema.

method

invoke

method

ainvoke

method

run

Run the tool.

method

arun

Run the tool asynchronously.

## Inherited from[RunnableSerializable](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSerializable)

### Methods

Mto_json

—

Serialize the `Runnable` to JSON.

Mconfigurable_fields

—

Configure particular `Runnable` fields at runtime.

Mconfigurable_alternatives

—

Configure alternatives for `Runnable` objects that can be set at runtime.

## Inherited from[Serializable](https://reference.langchain.com/python/langchain-core/load/serializable/Serializable)

### Attributes

Alc_secrets: dict[str, str]

—

A map of constructor argument names to secret ids.

Alc_attributes: dict[str, Any]

—

List of attribute names that should be included in the serialized kwargs.

### Methods

Mis_lc_serializable

—

Is this class serializable?

Mget_lc_namespace

—

Get the namespace of the LangChain object.

Mlc_id

—

Return a unique identifier for this class for serialization purposes.

Mto_json

—

Serialize the object to JSON.

Mto_json_not_implemented

—

Serialize a "not implemented" object.

## Inherited from[Runnable](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable)

### Attributes

AInputType: type[Input]

—

Input type.

AOutputType: type[Output]

—

Output Type.

Ainput_schema: TypeBaseModel

—

The type of input this `Runnable` accepts specified as a Pydantic model.

Aoutput_schema: TypeBaseModel

—

Output schema.

Aconfig_specs: list[ConfigurableFieldSpec]

—

List configurable fields for this `Runnable`.

### Methods

Mget_name

—

Get the name of the `Runnable`.

Mget_input_jsonschema

—

Get a JSON schema that represents the input to the `Runnable`.

Mget_output_schema

—

Get a Pydantic model that can be used to validate output to the `Runnable`.

Mget_output_jsonschema

—

Get a JSON schema that represents the output of the `Runnable`.

Mconfig_schema

—

The type of config this `Runnable` accepts specified as a Pydantic model.

Mget_config_jsonschema

—

Get a JSON schema that represents the config of the `Runnable`.

Mget_graph

—

Return a graph representation of this `Runnable`.

Mget_prompts

—

Return a list of prompts used by this `Runnable`.

Mpipe

—

Pipe `Runnable` objects.

Mpick

—

Pick keys from the output `dict` of this `Runnable`.

Massign

—

Assigns new fields to the `dict` output of this `Runnable`.

Mbatch

—

Default implementation runs invoke in parallel using a thread pool executor.

Mbatch_as_completed

—

Run `invoke` in parallel on a list of inputs.

Mabatch

—

Default implementation runs `ainvoke` in parallel using `asyncio.gather`.

Mabatch_as_completed

—

Run `ainvoke` in parallel on a list of inputs.

Mstream

—

Default implementation of `stream`, which calls `invoke`.

Mastream

—

Default implementation of `astream`, which calls `ainvoke`.

Mastream_log

—

Stream all output from a `Runnable`, as reported to the callback system.

Mastream_events

—

Generate a stream of events.

Mstream_events

—

Generate a stream of events synchronously.

Mtransform

—

Transform inputs to outputs.

Matransform

—

Transform inputs to outputs.

Mbind

—

Bind arguments to a `Runnable`, returning a new `Runnable`.

Mwith_config

—

Bind config to a `Runnable`, returning a new `Runnable`.

Mwith_listeners

—

Bind lifecycle listeners to a `Runnable`, returning a new `Runnable`.

Mwith_alisteners

—

Bind async lifecycle listeners to a `Runnable`.

Mwith_types

—

Bind input and output types to a `Runnable`, returning a new `Runnable`.

Mwith_retry

—

Create a new `Runnable` that retries the original `Runnable` on exceptions.

Mmap

—

Return a new `Runnable` that maps a list of inputs to a list of outputs.

Mwith_fallbacks

—

Add fallbacks to a `Runnable`, returning a new `Runnable`.

Mas_tool

—

Create a `BaseTool` from a `Runnable`.

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/tools/base.py#L434)

Version History
