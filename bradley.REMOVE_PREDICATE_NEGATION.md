# bradley.REMOVE_PREDICATE_NEGATION

Removes a `Predicate` negation: both the instance `negate()` and the static `Predicate.not(x)` return the un-negated receiver or argument as the result.

## Family / when it applies

Family `predicate`. Matches `INVOKEINTERFACE java/util/function/Predicate.negate()Ljava/util/function/Predicate;` and `INVOKESTATIC java/util/function/Predicate.not(Ljava/util/function/Predicate;)Ljava/util/function/Predicate;`. The static `not()` form is matched regardless of the constant-pool interface flag, because the ASM `itf` flag is a tag rather than dispatch semantics.

## What it changes

```java
Predicate<String> isBlank = String::isBlank;
Predicate<String> notBlank = isBlank.negate();
// after REMOVE_PREDICATE_NEGATION
Predicate<String> notBlank = isBlank;

Predicate<String> present = Predicate.not(String::isBlank);
// after REMOVE_PREDICATE_NEGATION
Predicate<String> present = String::isBlank;
```

## Why it matters / what a survivor tells you

A survivor means the negation is untested: no input makes the original predicate differ from its negation, or tests never exercise the predicate at all. It targets inverted-boolean and inverted-predicate bugs. Equivalent when the predicate is constant across tested inputs.

## Notes

Both forms are one-in, one-out, so the matched call is simply deleted and nothing is emitted; the frame is unchanged. Static `not` must not be popped, because its argument is the result. One mutant per matched `negate()`/`not()` call; a chained `not(...).negate()` yields two. No strict variant.

## Source

- [predicate/RemovePredicateNegationMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/predicate/RemovePredicateNegationMutator.java)
