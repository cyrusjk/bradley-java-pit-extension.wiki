# bradley.REMOVE_STREAM_SKIP_STRICT

Removes a `java.util.stream.Stream.skip(long)` stage and deletes the count expression, so a side-effecting count is not evaluated.

## Family / when it applies

Family `stream`. Matches exactly `INVOKEINTERFACE java/util/stream/Stream.skip(J)Ljava/util/stream/Stream;` with the interface flag set. If the count's instruction range spans a jump target the site is refused (warning logged, no mutant).

## What it changes

```java
List<String> rest = items.stream().skip(nextCount()).toList();

// after REMOVE_STREAM_SKIP_STRICT
// nextCount() is never called; leading elements are kept
List<String> rest = items.stream().toList();
```

## Why it matters / what a survivor tells you

A survivor means tests depend on neither the skip nor evaluation of the count expression. A test whose stream has more elements than the count, or whose count factory has a visible side effect, kills it. Equivalent when the tested stream has no more elements than the count. When the count expression is a constant, its observable behaviour is identical to `REMOVE_STREAM_SKIP`, though the ids are distinct mutants at the site.

## Notes

Not part of the `bradley.REMOVE_STREAM_STAGE` alias (swap forms only). A refused site leaves no mutant and is logged. Distinct mutation id from `REMOVE_STREAM_SKIP`.

## Source

- [stream/StrictRemoveStreamSkipMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StrictRemoveStreamSkipMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
- [stream/StreamStage.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StreamStage.java)
