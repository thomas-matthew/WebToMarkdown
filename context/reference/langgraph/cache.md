# Caching

## Classes

Class

### [BaseChannel](https://reference.langchain.com/python/langgraph/channels/base/BaseChannel)

Base class for all channels.

Class

### [InMemorySaver](https://reference.langchain.com/python/langgraph.checkpoint/memory/InMemorySaver)

An in-memory checkpoint saver.

This checkpoint saver stores checkpoints in memory using a `defaultdict`.

Class

### [PersistentDict](https://reference.langchain.com/python/langgraph.checkpoint/memory/PersistentDict)

Persistent dictionary with an API compatible with shelve and anydbm.

The dict is kept in memory, so the dictionary operations run as fast as
a regular dictionary.

Write to disk is delayed until clos

Class

### [SqliteSaver](https://reference.langchain.com/python/langgraph.checkpoint.sqlite/SqliteSaver)

A checkpoint saver that stores checkpoints in a SQLite database.

## Modules

Module

### [utils](https://reference.langchain.com/python/langgraph.checkpoint.sqlite/utils)

Module

### [aio](https://reference.langchain.com/python/langgraph.checkpoint.sqlite/aio)

## Constants

Attribute

### [Value](https://reference.langchain.com/python/langgraph/channels/base/Value)

Attribute

### [Update](https://reference.langchain.com/python/langgraph/channels/base/Update)

Attribute

### [Checkpoint](https://reference.langchain.com/python/langgraph/channels/base/Checkpoint)

Attribute

### [logger](https://reference.langchain.com/python/langgraph.checkpoint/memory/logger)

Attribute

### [MemorySaver](https://reference.langchain.com/python/langgraph.checkpoint/memory/MemorySaver)
