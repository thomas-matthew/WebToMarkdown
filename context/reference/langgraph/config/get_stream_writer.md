Functionv1.3.5 (latest)●Since v1.3

# get_stream_writer

Access LangGraph [`StreamWriter`](https://reference.langchain.com/python/langgraph/types/StreamWriter) from inside a graph node or entrypoint task at runtime.

Can be called from inside any [`StateGraph`](https://reference.langchain.com/python/langgraph/graph/state/StateGraph) node or
functional API [`task`](https://reference.langchain.com/python/langgraph/func/task).

```
get_stream_writer() -> StreamWriter
```

**Using with `StateGraph`:**

```
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, START
from langgraph.config import get_stream_writer

class State(TypedDict):
    foo: int

def my_node(state: State):
    my_stream_writer = get_stream_writer()
    my_stream_writer({"custom_data": "Hello!"})
    return {"foo": state["foo"] + 1}

graph = (
    StateGraph(State)
    .add_node(my_node)
    .add_edge(START, "my_node")
    .compile(store=store)
)

for chunk in graph.stream({"foo": 1}, stream_mode="custom"):
    print(chunk)
```

Copy

```
{"custom_data": "Hello!"}
```

Copy

**Using with functional API:**

```
from langgraph.func import entrypoint, task
from langgraph.config import get_stream_writer

@task
def my_task(value: int):
    my_stream_writer = get_stream_writer()
    my_stream_writer({"custom_data": "Hello!"})
    return value + 1

@entrypoint(store=store)
def workflow(value: int):
    return my_task(value).result()

for chunk in workflow.stream(1, stream_mode="custom"):
    print(chunk)
```

Copy

```
{"custom_data": "Hello!"}
```

Copy

## Used in Docs

* [Custom stream channels](https://docs.langchain.com/oss/python/langgraph/frontend/custom-stream-channels)
* [Event streaming](https://docs.langchain.com/oss/python/langgraph/event-streaming)
* [Streaming](https://docs.langchain.com/oss/python/langchain/streaming)
* [Streaming](https://docs.langchain.com/oss/python/langgraph/streaming)

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/452cf7cd7941c826eac700af27374650198dca13/libs/langgraph/langgraph/config.py#L110)

Version History
