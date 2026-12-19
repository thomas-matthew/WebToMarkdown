Functionv1.3.5 (latest)●Since v1.3

# get_store

Access LangGraph store from inside a graph node or entrypoint task at runtime.

Can be called from inside any [`StateGraph`](https://reference.langchain.com/python/langgraph/graph/state/StateGraph) node or
functional API [`task`](https://reference.langchain.com/python/langgraph/func/task), as long as the `StateGraph` or the [`entrypoint`](https://reference.langchain.com/python/langgraph/func/entrypoint)
was initialized with a store, e.g.:

```
# with StateGraph
graph = (
    StateGraph(...)
    ...
    .compile(store=store)
)

# or with entrypoint
@entrypoint(store=store)
def workflow(inputs):
    ...
```

Copy

```
get_store() -> BaseStore
```

**Using with `StateGraph`:**

```
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, START
from langgraph.store.memory import InMemoryStore
from langgraph.config import get_store

store = InMemoryStore()
store.put(("values",), "foo", {"bar": 2})

class State(TypedDict):
    foo: int

def my_node(state: State):
    my_store = get_store()
    stored_value = my_store.get(("values",), "foo").value["bar"]
    return {"foo": stored_value + 1}

graph = (
    StateGraph(State)
    .add_node(my_node)
    .add_edge(START, "my_node")
    .compile(store=store)
)

graph.invoke({"foo": 1})
```

Copy

```
{"foo": 3}
```

Copy

**Using with functional API:**

```
from langgraph.func import entrypoint, task
from langgraph.store.memory import InMemoryStore
from langgraph.config import get_store

store = InMemoryStore()
store.put(("values",), "foo", {"bar": 2})

@task
def my_task(value: int):
    my_store = get_store()
    stored_value = my_store.get(("values",), "foo").value["bar"]
    return stored_value + 1

@entrypoint(store=store)
def workflow(value: int):
    return my_task(value).result()

workflow.invoke(1)
```

Copy

```
3
```

Copy

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/452cf7cd7941c826eac700af27374650198dca13/libs/langgraph/langgraph/config.py#L22)

Version History
