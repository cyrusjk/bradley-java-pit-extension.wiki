# bradley.SWAP_MAP_MUTINY

Swaps Mutiny `Multi.flatMap` with `Multi.concatMap` in either direction; a pure method-name rename with the same descriptor.

## Family / when it applies

Family `mutiny`. Matches `INVOKEINTERFACE` calls on `io/smallrye/mutiny/Multi` with name `flatMap` or `concatMap` and descriptor `(Ljava/util/function/Function;)Lio/smallrye/mutiny/Multi;`. `Uni`, other owners and other overloads are not matched.

## What it changes

```java
Multi<String> out = multi.flatMap(this::expand);
// after SWAP_MAP_MUTINY
Multi<String> out = multi.concatMap(this::expand);

// and concatMap is renamed to flatMap
```

## Why it matters / what a survivor tells you

A survivor means tests do not distinguish `flatMap`'s merged, concurrent subscriptions from `concatMap`'s sequential order-preserving subscriptions on `Multi`. Tests with a single item or a synchronous source cannot distinguish them. Equivalent when only one item is emitted or ordering and concurrency are unobservable.

## Notes

Requires Mutiny on the classpath and `Multi` in the analysed code; projects without Mutiny yield no mutants from this id. Only `Multi` is matched, not `Uni`. The rewrite does not change the descriptor, so the mutant stays verifiable and keeps the same subscription types. Pure name rename, frame-neutral; one mutant per matched call site.

## Source

- [reactive/mutiny/SwapMapMutinyMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/reactive/mutiny/SwapMapMutinyMutator.java)
