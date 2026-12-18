# bradley.REMOVE_STREAM_LIMIT

Removes a `java.util.stream.Stream.limit(long)` stage, discarding the bound and leaving the stream untruncated.

## Family / when it applies

Family `stream`. Matches exactly `INVOKEINTERFACE java/util/stream/Stream.limit(J)Ljava/util/stream/Stream;` with the interface flag set. Primitive streams and other owners are not matched.

## What it changes

```java
List<String> firstTen = items.stream().limit(10).toList();

// after REMOVE_STREAM_LIMIT
List<String> firstTen = items.stream().toList();
```

## Why it matters / what a survivor tells you

A survivor means truncation is untested: input sizes never exceed the bound, or assertions do not check cardinality at the boundary. Tests that assert the number of results or their exact contents for a stream longer than the bound kill it. Equivalent when every tested stream has at most the limit's elements; `limit(0)` removed returns all elements, so a test asserting empty output would kill it.

## Notes

The bound expression is still evaluated under this swap form and then discarded; `REMOVE_STREAM_LIMIT_STRICT` deletes it. When the bound is a constant, the two forms differ only in whether the constant push is deleted. One mutant per matched call site. Included in the `bradley.REMOVE_STREAM_STAGE` family alias.

## Source

- [stream/RemoveStreamLimitMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/RemoveStreamLimitMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
- [stream/StreamStage.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StreamStage.java)
