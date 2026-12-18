# bradley.REMOVE_STREAM_SKIP

Removes a `java.util.stream.Stream.skip(long)` stage, discarding the count and leaving the stream un-skipped.

## Family / when it applies

Family `stream`. Matches exactly `INVOKEINTERFACE java/util/stream/Stream.skip(J)Ljava/util/stream/Stream;` with the interface flag set. Primitive streams and other owners are not matched.

## What it changes

```java
List<String> rest = items.stream().skip(1).toList();

// after REMOVE_STREAM_SKIP
List<String> rest = items.stream().toList();
```

## Why it matters / what a survivor tells you

A survivor means skipping is untested: tests do not check that leading elements are dropped, or the inputs have no leading elements. Tests that assert the first surviving element or the full remaining list kill it. Equivalent when every tested stream has no more than the count's elements (`skip(0)` removal is a no-op), or the count is 0.

## Notes

The count expression is still evaluated under this swap form and then discarded; `REMOVE_STREAM_SKIP_STRICT` deletes it. When the count is a constant, the two forms differ only in whether the constant push is deleted. One mutant per matched call site. Included in the `bradley.REMOVE_STREAM_STAGE` family alias.

## Source

- [stream/RemoveStreamSkipMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/RemoveStreamSkipMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
- [stream/StreamStage.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StreamStage.java)
