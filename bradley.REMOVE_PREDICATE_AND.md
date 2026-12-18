# bradley.REMOVE_PREDICATE_AND

Removes a `Predicate.and(Predicate)` call: the receiver becomes the result and the right-hand predicate no longer applies. The argument expression is still evaluated under this swap form.

## Family / when it applies

Family `predicate`. Matches exactly `INVOKEINTERFACE java/util/function/Predicate.and(Ljava/util/function/Predicate;)Ljava/util/function/Predicate;` with the interface flag set. Boolean `&&` inside a lambda compiles to branches and is not matched; only explicit `Predicate.and` composition is.

## What it changes

```java
Predicate<String> nonEmpty = s -> !s.isEmpty();
Predicate<String> valid = nonEmpty.and(s -> s.startsWith("a"));

// after REMOVE_PREDICATE_AND
Predicate<String> valid = nonEmpty;
```

## Why it matters / what a survivor tells you

A survivor means the conjunction's right-hand condition is untested: no input satisfies the left predicate while failing the right one, or assertions do not distinguish the combined predicate from the left alone. It targets missing combinations of conditions. Equivalent when the right-hand predicate is implied by the left for all inputs, which makes it redundant.

## Notes

Only the swap form exists; there is no strict variant. The right-hand predicate object is constructed but never invoked as part of the resulting predicate; the expression that builds it still runs, and its value is discarded. One mutant per matched call site; frame-neutral, no buffering.

## Source

- [predicate/RemovePredicateAndMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/predicate/RemovePredicateAndMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
