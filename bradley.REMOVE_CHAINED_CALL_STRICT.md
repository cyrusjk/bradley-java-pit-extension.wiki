# bradley.REMOVE_CHAINED_CALL_STRICT

Removes an instance call whose return type is its declaring owner type and deletes the instructions that produced its argument, so a side-effecting argument is not evaluated. The receiver becomes the result.

## Family / when it applies

Family `chain`. Same site predicate as `REMOVE_CHAINED_CALL`: a non-static call whose return type equals its owner type, excluding static factories and the dedicated fluent stage owners (`Stream`, Reactor `Flux`/`Mono`, RxJava 3 `Observable`/`Flowable`, Akka `Source`/`Flow`, Mutiny `Multi`). In addition, a site is refused (one warning logged, no mutant) when the argument instruction range spans a jump target.

## What it changes

```java
StringBuilder b = new StringBuilder();
b.append(sideEffect());

// after REMOVE_CHAINED_CALL:        sideEffect() runs, its value is discarded
// after REMOVE_CHAINED_CALL_STRICT: sideEffect() is never called; b unchanged

String s = input.trim().toLowerCase();
// zero-argument stages behave as in REMOVE_CHAINED_CALL
```

## Why it matters / what a survivor tells you

A survivor means tests do not depend on the call's effect or on the argument's side effect. Comparing this id with `REMOVE_CHAINED_CALL` separates the two dependencies: a kill only under this id points at the argument evaluation. Equivalent when the call is a genuine no-op on the tested inputs and the argument is pure.

## Notes

Zero-argument calls (for example `trim()`) have no argument to delete and behave like `REMOVE_CHAINED_CALL`. If the argument spans a jump target the site is left unmutated and named in the run log, not reported as a mutant. Instructions before the argument stream to the delegate; only a bounded window of the argument expression is held.

## Source

- [chain/StrictRemoveChainedCallMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/chain/StrictRemoveChainedCallMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
- [chain/ChainedCallMutatorFactory.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/chain/ChainedCallMutatorFactory.java)
