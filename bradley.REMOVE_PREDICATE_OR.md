# bradley.REMOVE_PREDICATE_OR

Removes a `Predicate.or(Predicate)` call: the receiver becomes the result and the right-hand predicate no longer applies. The argument expression is still evaluated under this swap form.

## Family / when it applies

Family `predicate`. Matches exactly `INVOKEINTERFACE java/util/function/Predicate.or(Ljava/util/function/Predicate;)Ljava/util/function/Predicate;` with the interface flag set. Boolean `||` inside a lambda compiles to branches and is not matched; only explicit `Predicate.or` composition is.

## What it changes

```java
Predicate<String> blank = String::isBlank;
Predicate<String> valid = blank.or(s -> s.chars().allMatch(Character::isDigit));

// after REMOVE_PREDICATE_OR
Predicate<String> valid = blank;
```

## Why it matters / what a survivor tells you

A survivor means the alternation's right-hand condition is untested: no input fails the left predicate and passes the right one, or assertions do not distinguish the combined predicate from the left alone. It targets missing alternative conditions. Equivalent when the right-hand predicate is always false under the left's failure for all inputs, which makes it redundant.

## Notes

Only the swap form exists; there is no strict variant. The right-hand predicate object is constructed but never invoked as part of the resulting predicate; the expression that builds it still runs, and its value is discarded. One mutant per matched call site; frame-neutral, no buffering.

## Source

- [predicate/RemovePredicateOrMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/predicate/RemovePredicateOrMutator.java)
- [frame/RemoveCallBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveCallBase.java)
