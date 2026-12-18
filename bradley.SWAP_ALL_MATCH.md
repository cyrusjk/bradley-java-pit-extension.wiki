# bradley.SWAP_ALL_MATCH

Swaps `Stream.allMatch` with `Stream.anyMatch` in either direction: receiver and predicate are unchanged, only the method name is rewritten.

## Family / when it applies

Family `swap`. Matches `INVOKEINTERFACE java/util/stream/Stream` with name `allMatch` or `anyMatch`, descriptor `(Ljava/util/function/Predicate;)Z`, and the interface flag set. Both directions are rewritten (`allMatch` to `anyMatch` and `anyMatch` to `allMatch`). Primitive streams and other owners are not matched.

## What it changes

```java
boolean allPositive = numbers.stream().allMatch(n -> n > 0);
// after SWAP_ALL_MATCH
boolean allPositive = numbers.stream().anyMatch(n -> n > 0);

boolean anyNull = values.stream().anyMatch(Objects::isNull);
// after SWAP_ALL_MATCH
boolean anyNull = values.stream().allMatch(Objects::isNull);
```

## Why it matters / what a survivor tells you

A survivor means quantifier boundary tests are missing: a suite with only all-true or only all-false inputs cannot tell the two apart. A mixed input (one element passing, one failing) is needed to kill it. Equivalent when the predicate is constant across all tested inputs, or the stream is empty (both quantifiers return true on an empty stream).

## Notes

Only the reference `Stream` interface is matched, not `IntStream`/`LongStream`/`DoubleStream`. A pure name swap with an identical descriptor, so it is frame-neutral and streaming; one mutant per matched call site. Each mutation record names its direction (for example 'swapped Stream.allMatch for Stream.anyMatch').

## Source

- [swap/SwapAllMatchMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/swap/SwapAllMatchMutator.java)
