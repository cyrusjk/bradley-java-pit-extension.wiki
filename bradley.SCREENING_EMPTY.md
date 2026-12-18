# bradley.SCREENING_EMPTY

Replaces the entire body of a method whose return type has an empty-instance convention with that empty value: `""`, `List.of()`/`Set.of()`/`Map.of()`, `Optional.empty()`, `Stream.empty()` or the reactive empty publisher.

## Family / when it applies

Family `screening`. One mutant per eligible method whose erased return type is one of: `String`, `Collection`, `List`, `Set`, `Map`, `Optional`, `OptionalInt`, `OptionalLong`, `OptionalDouble`, `java.util.stream.Stream`, Reactor `Mono`/`Flux`, RxJava 3 `Maybe`/`Flowable`. `Collection` maps to `List.of()` (a list is a collection). Arrays are not in this slice; they fall to `SCREENING_NULL`.

## What it changes

```java
List<String> tags(Item item) {
    return item.getTags();
}

// after SCREENING_EMPTY
List<String> tags(Item item) {
    return List.of();
}
```

Per-type empty values: `String` -> `""`; `Collection`/`List` -> `List.of()`; `Set` -> `Set.of()`; `Map` -> `Map.of()`; `Optional*` -> `empty()`; `Stream` -> `Stream.empty()`; `Mono`/`Flux` -> `empty()`; `Maybe`/`Flowable` -> `empty()`.

## Why it matters / what a survivor tells you

A survivor means empty-result behaviour is untested: no input produces an empty result, or assertions do not distinguish empty from non-empty or from null. It targets empty-versus-null contract bugs and unexercised empty branches. Equivalent when the method already returns the empty instance for all tested inputs.

## Notes

Eligibility: non-abstract, non-native, non-synthetic, non-bridge, not a constructor or static initialiser. The whole body is replaced, so all internal side effects are skipped. Each eligible method yields one mutant; `bradley.SCREENING` is the family alias. Reactive return types only match if the code under mutation actually declares those return types.

## Source

- [screening/ScreeningEmptyMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningEmptyMutator.java)
- [screening/ScreeningBody.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningBody.java)
- [screening/ScreeningMutatorFactory.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningMutatorFactory.java)
