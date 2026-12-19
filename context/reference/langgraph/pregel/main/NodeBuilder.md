Classv1.3.5 (latest)●Since v1.3

# NodeBuilder

```
NodeBuilder(
    self,
)
```

## Constructors

constructor

__init__

## Methods

method

subscribe_only

Subscribe to a single channel.

method

subscribe_to

Add channels to subscribe to.

Node will be invoked when any of these channels are updated, with a dict of the
channel values as input.

method

read_from

Adds the specified channels to read from, without subscribing to them.

method

do

Adds the specified node.

method

write_to

Add channel writes.

method

meta

Add tags or metadata to the node.

method

add_retry_policies

Adds retry policies to the node.

method

add_cache_policy

Adds cache policies to the node.

method

set_timeout

Set the per-attempt timeout policy for this node.

method

build

Builds the node.

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/452cf7cd7941c826eac700af27374650198dca13/libs/langgraph/langgraph/pregel/main.py#L215)

Version History
