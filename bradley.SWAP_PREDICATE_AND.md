# bradley.SWAP_PREDICATE_AND

Rewrites `Predicate.and(Predicate)` to `Predicate.or(Predicate)`; receiver and argument are unchanged.

## Family / when it applies

Family `predicate`. Matches exactly `INVOKEINTERFACE java/util/function/Predicate.and(Ljava/util/function/Predicate;)Ljava/util/function/Predicate;` with the interface flag set. Boolean `&&` inside a lambda is not matched.

## What it changes

```java
Predicate<String> longName = s -> s.length() > 3;
Predicate<String> valid = longName.and(s -> s.startsWith("x"));

// after SWAP_PREDICATE_AND
Predicate<String> valid = longName.or(s -> s.startsWith("x"));
```

## Why it matters / what a survivor tells you

A survivor means the difference between conjunction and disjunction is untested: no input makes one operand pass while the other fails, or the predicate is never exercised. A test with one operand passing and the other failing is required; inputs that pass both or fail both give the same result under either operator. This is the predicate-composition analogue of swapping `&&` for `||`. Equivalent when both predicates agree on every tested input.

## Notes

Pure method-name rewrite with the same descriptor and receiver/argument, so it is frame-neutral; one mutant per matched site. Only the `Predicate` interface call (`INVOKEINTERFACE` with the interface flag) is rewritten. The counterpart is `SWAP_PREDICATE_OR`, and the two can be selected independently.

## Source

- [predicate/SwapPredicateAndMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/predicate/SwapPredicateAndMutator.java)
