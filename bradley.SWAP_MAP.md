# bradley.SWAP_MAP

Swaps a reactive flattening combinator on Reactor `Flux` or RxJava 3 `Observable`/`Flowable`: `concatMap`, `flatMap` or `switchMap` is renamed to each of the other two. Each matched site yields two mutants, one per alternative.

## Family / when it applies

Family `reactive`. Matches `INVOKEVIRTUAL` or `INVOKEINTERFACE` calls to:
- `reactor.core.publisher.Flux.concatMap`/`flatMap`/`switchMap` with descriptor `(Ljava/util/function/Function;)Lreactor/core/publisher/Flux;`
- `io.reactivex.rxjava3.core.Observable.concatMap`/`flatMap`/`switchMap` with descriptor `(Lio/reactivex/rxjava3/functions/Function;)Lio/reactivex/rxjava3/core/Observable;`
- `io.reactivex.rxjava3.core.Flowable.concatMap`/`flatMap`/`switchMap` with descriptor `(Lio/reactivex/rxjava3/functions/Function;)Lio/reactivex/rxjava3/core/Flowable;`

Overloads with a different signature (for example the prefetch overloads) are not matched, nor are hand-rolled types with the same method names. Reactor `Mono` and RxJava `Maybe`/`Single`/`Completable` are not matched.

## What it changes

```java
Flux<String> out = flux.flatMap(this::expand);

// after SWAP_MAP, two mutants:
Flux<String> out = flux.concatMap(this::expand);   // ordered, sequential
Flux<String> out = flux.switchMap(this::expand);   // cancels previous inner
```

## Why it matters / what a survivor tells you

A survivor means tests do not distinguish flattening semantics: `concatMap` preserves order and runs sequentially, `flatMap` merges concurrently (order is unspecified), and `switchMap` cancels the previous inner publisher. Tests with a single inner publisher or order-independent assertions cannot kill the swap. It targets ordering, cancellation and concurrency bugs. Equivalent when only one inner publisher is emitted or ordering and concurrency are unobservable.

## Notes

Requires Reactor or RxJava 3 types in the analysed bytecode; a project without them gets no mutants from this id. Each site registers two distinct mutation ids with the same description prefix; the emitted code is a pure method-name rename with the same descriptor and no stack change.

## Source

- [reactive/SwapMapMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/reactive/SwapMapMutator.java)
