# bradley.REMOVE_STREAM_FILTER

Removes a `java.util.stream.Stream.filter` stage: the predicate object is still built, but the predicate is never applied and no element is dropped.

## Family / when it applies

Family `stream`. Matches exactly `INVOKEINTERFACE java/util/stream/Stream.filter(Ljava/util/function/Predicate;)Ljava/util/stream/Stream;` with the interface flag set. Only the reference `Stream` type; primitive streams (`IntStream`, `LongStream`, `DoubleStream`) and other owners with a `filter` method are not matched. Lambdas and method references both match.

## What it changes

```java
List<String> out = items.stream()
    .filter(s -> s.startsWith("a"))
    .toList();

// after REMOVE_STREAM_FILTER
List<String> out = items.stream()
    .toList();
```

## Why it matters / what a survivor tells you

A survivor means the filter's exclusion is untested: no test input fails the predicate, or assertions do not distinguish filtered from unfiltered output. It targets missing negative cases. Equivalent when the predicate is always true for every tested input or the stream is empty.

## Notes

The family alias `bradley.REMOVE_STREAM_STAGE` selects this swap form. The strict variant `REMOVE_STREAM_FILTER_STRICT` also deletes the instructions that build the predicate argument. Both are frame-neutral: dropping the call and argument leaves the receiver on the stack. A method whose stack shape cannot be established yields no mutants and a warning.

## Source

- [stream/RemoveStreamFilterMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/RemoveStreamFilterMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
- [stream/StreamStage.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StreamStage.java)
