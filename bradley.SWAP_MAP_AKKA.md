# bradley.SWAP_MAP_AKKA

Swaps Akka Streams flattening combinators on javadsl `Source` and `Flow`: `flatMapConcat(Function)` becomes `flatMapMerge(1, Function)`, and `flatMapMerge(int, Function)` becomes `flatMapConcat(Function)`.

## Family / when it applies

Family `akka`. Matches `INVOKEVIRTUAL` calls on `akka/stream/javadsl/Source` or `akka/stream/javadsl/Flow` with exactly these descriptors:
- `flatMapConcat(Lakka/japi/function/Function;)Lakka/stream/javadsl/Source;` (or `Flow`)
- `flatMapMerge(ILakka/japi/function/Function;)Lakka/stream/javadsl/Source;` (or `Flow`)

Other owners, names and overloads are not matched.

## What it changes

```java
Source<String> src = Source.single("a").flatMapConcat(this::expand);
// after SWAP_MAP_AKKA
Source<String> src = Source.single("a").flatMapMerge(1, this::expand);

// reverse direction:
Flow<String, NotUsed> f = flow.flatMapMerge(8, this::expand);
// after SWAP_MAP_AKKA
Flow<String, NotUsed> f = flow.flatMapConcat(this::expand);
```

## Why it matters / what a survivor tells you

A survivor means tests do not distinguish ordered sequential flattening from bounded parallel merging. On Akka Streams, `flatMapMerge` is concurrent and may interleave or reorder elements while `flatMapConcat` preserves order; a test with one element or a synchronous single substream cannot tell them apart. Equivalent on one-element sources or where concurrency is 1 and ordering and backpressure are indistinguishable.

## Notes

This is the one operator here that changes arity: `concat` to `merge` inserts `ICONST_1` as the parallelism argument (and raises `maxStack` by one); `merge` to `concat` deletes the `int` expression and refuses the site (warning logged, no mutant) if that expression spans a jump target. Only Akka Streams javadsl `Source`/`Flow` bytecode is matched; projects without Akka Streams get no mutants from this id.

## Source

- [reactive/akka/SwapMapAkkaMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/reactive/akka/SwapMapAkkaMutator.java)
