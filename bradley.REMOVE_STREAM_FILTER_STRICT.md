# bradley.REMOVE_STREAM_FILTER_STRICT

Removes a `java.util.stream.Stream.filter` stage and deletes the instructions that build its predicate argument, so a side-effecting predicate factory is not evaluated either.

## Family / when it applies

Family `stream`. Matches exactly `INVOKEINTERFACE java/util/stream/Stream.filter(Ljava/util/function/Predicate;)Ljava/util/stream/Stream;` with the interface flag set, as `REMOVE_STREAM_FILTER` does. The predicate expression must be a contiguous instruction range; if it spans a jump target (for example a ternary) the site is refused, one warning is logged and no mutant is produced.

## What it changes

```java
List<String> out = items.stream()
    .filter(loadPredicate())
    .toList();

// after REMOVE_STREAM_FILTER:
//   loadPredicate() runs, its predicate is ignored
// after REMOVE_STREAM_FILTER_STRICT:
//   loadPredicate() is never called
List<String> out = items.stream()
    .toList();
```

## Why it matters / what a survivor tells you

A survivor means tests do not assert which elements are filtered, or do not notice the predicate factory's side effects. Compared with `REMOVE_STREAM_FILTER`, a kill here shows the test depended on evaluation of the argument itself. Equivalent when the predicate is always true for tested inputs or the stream is empty.

## Notes

The strict form is a separate operator because deleting the argument is a different semantic, not a flag. It registers a distinct mutation id, so both mutants can exist at one site. A site whose argument spans a jump target is left unmutated and named in the run log. Not part of the `bradley.REMOVE_STREAM_STAGE` alias, which selects the swap forms only.

## Source

- [stream/StrictRemoveStreamFilterMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StrictRemoveStreamFilterMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
- [stream/StreamStage.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StreamStage.java)
