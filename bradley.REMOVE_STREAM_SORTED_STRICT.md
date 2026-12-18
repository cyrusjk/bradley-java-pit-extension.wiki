# bradley.REMOVE_STREAM_SORTED_STRICT

Removes a `java.util.stream.Stream.sorted` stage and, for the comparator form, deletes the comparator expression. For the no-argument `sorted()` it only removes the call.

## Family / when it applies

Family `stream`. Matches the same two `Stream` descriptors as `REMOVE_STREAM_SORTED`. For a comparator argument that spans a jump target the site is refused (warning logged, no mutant). The no-argument `sorted()` has an empty argument range, so its strict form is equivalent to the swap form.

## What it changes

```java
List<String> byLength = names.stream()
    .sorted(loadComparator())
    .toList();

// after REMOVE_STREAM_SORTED_STRICT
// loadComparator() is not called; the order is the encounter order
List<String> byLength = names.stream().toList();

names.stream().sorted().toList();
// becomes names.stream().toList()
```

## Why it matters / what a survivor tells you

A survivor means tests do not assert ordering and do not notice the comparator factory's side effects. Equivalent when tested input is already ordered or has at most one element. For the no-argument overload this mutant is behaviourally identical to `REMOVE_STREAM_SORTED`.

## Notes

A refused comparator site leaves no mutant and is named in the run log. Not part of the `bradley.REMOVE_STREAM_STAGE` alias, which selects the swap forms only. The strict and swap ids are distinct mutants at the same site.

## Source

- [stream/StrictRemoveStreamSortedMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StrictRemoveStreamSortedMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
- [stream/StreamStage.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/stream/StreamStage.java)
