# bradley.REMOVE_STREAM_LIMIT_STRICT

Removes a `java.util.stream.Stream.limit(long)` stage and deletes the bound expression, so a side-effecting bound is not evaluated.

## Family / when it applies

Family `stream`. Matches exactly `INVOKEINTERFACE java/util/stream/Stream.limit(J)Ljava/util/stream/Stream;` with the interface flag set. If the bound's instruction range spans a jump target the site is refused (warning logged, no mutant).

## What it changes

```java
List<String> first = items.stream().limit(nextBound()).toList();

// after REMOVE_STREAM_LIMIT_STRICT
// nextBound() is never called; the stage is gone
List<String> first = items.stream().toList();
```

## Why it matters / what a survivor tells you

A survivor means tests depend on neither the truncation nor evaluation of the bound expression. A test whose stream exceeds the bound, or whose bound factory has a visible side effect, kills it. Equivalent when every tested stream is shorter than the bound. When the bound is a constant expression, its observable behaviour is identical to `REMOVE_STREAM_LIMIT`, yet the two ids still register as distinct mutants at the site.

## Notes

Not part of the `bradley.REMOVE_STREAM_STAGE` alias (swap forms only). A refused site leaves no mutant and is logged. Distinct mutation id from `REMOVE_STREAM_LIMIT`.

## Source

- [stream/StrictRemoveStreamLimitMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StrictRemoveStreamLimitMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
- [stream/StreamStage.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StreamStage.java)
