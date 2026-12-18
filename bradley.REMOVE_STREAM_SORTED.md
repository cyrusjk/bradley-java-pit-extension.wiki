# bradley.REMOVE_STREAM_SORTED

Removes a `java.util.stream.Stream.sorted` stage — both the natural-order `sorted()` and the comparator form `sorted(Comparator)`.

## Family / when it applies

Family `stream`. Matches exactly `INVOKEINTERFACE java/util/stream/Stream.sorted()Ljava/util/stream/Stream;` and `sorted(Ljava/util/Comparator;)Ljava/util/stream/Stream;` with the interface flag set. Primitive streams and other owners are not matched.

## What it changes

```java
List<String> sorted = names.stream().sorted().toList();
// after REMOVE_STREAM_SORTED
List<String> sorted = names.stream().toList();

List<String> byLength = names.stream()
    .sorted(Comparator.comparing(String::length))
    .toList();
// after REMOVE_STREAM_SORTED
List<String> byLength = names.stream().toList();
```

## Why it matters / what a survivor tells you

A survivor means ordering is not asserted: tests compare collections as sets, use at most one element, or feed already-sorted input. A test asserting exact list order for unsorted input kills it. Equivalent when every tested input is already in the requested order (or has at most one element).

## Notes

Under the swap form a comparator expression is still evaluated and then discarded; `REMOVE_STREAM_SORTED_STRICT` deletes it. For the zero-argument `sorted()` the two forms have no argument to differ over. One mutant per matched call site. Included in the `bradley.REMOVE_STREAM_STAGE` family alias.

## Source

- [stream/RemoveStreamSortedMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/RemoveStreamSortedMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
- [stream/StreamStage.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StreamStage.java)
