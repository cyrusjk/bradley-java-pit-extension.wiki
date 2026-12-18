# bradley.SWAP_PREDICATE_OR

Rewrites `Predicate.or(Predicate)` to `Predicate.and(Predicate)`; receiver and argument are unchanged.

## Family / when it applies

Family `predicate`. Matches exactly `INVOKEINTERFACE java/util/function/Predicate.or(Ljava/util/function/Predicate;)Ljava/util/function/Predicate;` with the interface flag set. Boolean `||` inside a lambda is not matched.

## What it changes

```java
Predicate<String> empty = String::isEmpty;
Predicate<String> invalid = empty.or(s -> s.startsWith("!"));

// after SWAP_PREDICATE_OR
Predicate<String> invalid = empty.and(s -> s.startsWith("!"));
```

## Why it matters / what a survivor tells you

A survivor means the difference between disjunction and conjunction is untested: no input makes one operand pass while the other fails, or the predicate is never exercised. Tests that only supply inputs satisfying the left predicate, or failing both, cannot tell `or` from `and`; a test where the left fails and the right passes is needed to kill it. Equivalent when both predicates agree on every tested input, for example when the left operand is always true.

## Notes

Pure method-name rewrite with the same descriptor and receiver/argument, so it is frame-neutral; one mutant per matched site. Only the `Predicate` interface call (`INVOKEINTERFACE` with the interface flag) is rewritten. The counterpart is `SWAP_PREDICATE_AND`, and the two can be selected independently.

## Source

- [predicate/SwapPredicateOrMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/predicate/SwapPredicateOrMutator.java)
