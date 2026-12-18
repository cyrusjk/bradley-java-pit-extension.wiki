# bradley.REMOVE_STREAM_DISTINCT

Removes a `java.util.stream.Stream.distinct()` stage, leaving duplicate elements in the pipeline.

## Family / when it applies

Family `stream`. Matches exactly `INVOKEINTERFACE java/util/stream/Stream.distinct()Ljava/util/stream/Stream;` with the interface flag set. Primitive streams and other owners with a `distinct()` method are not matched.

## What it changes

```java
List<String> names = list.stream()
    .filter(Objects::nonNull)
    .distinct()
    .toList();

// after REMOVE_STREAM_DISTINCT
List<String> names = list.stream()
    .filter(Objects::nonNull)
    .toList();
```

## Why it matters / what a survivor tells you

A survivor means uniqueness is not asserted: tests do not include duplicate inputs, or assertions ignore multiplicity. A test that compares the full list of results for an input containing duplicates is the usual killer. It targets de-duplication bugs in pipelines. Equivalent when the upstream is already unique (for example a `Set` source), which makes the stage redundant for tested inputs.

## Notes

The stage takes no argument, so there is no `_STRICT` variant; swap and strict removal would coincide. The call is dropped and the receiver (the upstream `Stream`) remains as the result; the encounter order of the remaining elements is preserved. Included in the `bradley.REMOVE_STREAM_STAGE` family alias.

## Source

- [stream/RemoveStreamDistinctMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/RemoveStreamDistinctMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
- [stream/StreamStage.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StreamStage.java)
