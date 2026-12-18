# bradley.REMOVE_CHAINED_CALL

Removes an instance call whose return type is its declaring owner type — the fluent/builder shape — discarding the call and its arguments after evaluation, leaving the receiver as the result.

## Family / when it applies

Family `chain`. The predicate is the type, not the name: matches any non-static call (`INVOKEVIRTUAL`, `INVOKEINTERFACE`, `INVOKESPECIAL`) whose descriptor's return type equals its owner type. Static factories (`INVOKESTATIC`) and calls whose return type differs are excluded. Fluent generic stage owners handled by dedicated operators are excluded by name: `java.util.stream.Stream`, Reactor `Flux`/`Mono`, RxJava 3 `Observable`/`Flowable`, Akka `Source`/`Flow`, Mutiny `Multi`. Any other owner-returning method matches, not just named builders.

## What it changes

```java
String s = input.trim().toLowerCase();
// removing trim():        input.toLowerCase()
// removing toLowerCase(): input.trim()

String s = new StringBuilder("a").append(sideEffect()).toString();
// after REMOVE_CHAINED_CALL:
// new StringBuilder("a").toString()   — sideEffect() still runs, value discarded
```

## Why it matters / what a survivor tells you

A survivor means the removed stage's effect is not asserted: builders and fluent chains often transform state or produce a value, and removing a stage should change the result. If all tests still pass, either the stage is redundant for the tested inputs or those inputs do not distinguish the chain with and without it. Noise when a call is a genuine no-op for all tested inputs.

## Notes

The swap form matches by erased descriptor only; generic owners whose stage changes the element type are carved out by the owner list because the erased descriptor cannot tell them apart. The strict variant `REMOVE_CHAINED_CALL_STRICT` also deletes the argument expression. Both rewrites are frame-neutral: the receiver remains and the return type equals the owner. A method whose stack shape cannot be established yields no mutants and a warning.

## Source

- [chain/RemoveChainedCallMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/chain/RemoveChainedCallMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
- [chain/ChainedCallMutatorFactory.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/chain/ChainedCallMutatorFactory.java)
