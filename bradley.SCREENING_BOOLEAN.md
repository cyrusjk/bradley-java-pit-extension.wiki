# bradley.SCREENING_BOOLEAN

Replaces the entire body of a method returning `boolean` or `Boolean` with the constant `false` (`Boolean.FALSE` for the boxed type).

## Family / when it applies

Family `screening`. One mutant per eligible method: non-abstract, non-native, non-synthetic, non-bridge, not a constructor and not a static initialiser. The slice is selected by erased return type: primitive `boolean` and `java.lang.Boolean`.

## What it changes

```java
boolean isEmpty(List<?> items) {
    if (items == null) throw new IllegalArgumentException();
    return items.isEmpty();
}

// after SCREENING_BOOLEAN
boolean isEmpty(List<?> items) {
    return false;
}
```

## Why it matters / what a survivor tells you

A survivor means no test exercises a true result, or none asserts it: the true path and any body side effects are untested. Equivalent when the method already returns false for every tested input, or its result is never observed.

## Notes

The whole body is replaced, so argument checks, exceptions and side effects inside the method are skipped; argument expressions at call sites still run. The five screening slices are disjoint (void, boolean, numeric zero, empty instance, null), so each eligible method yields one mutant from exactly one id. Reported at the method's first source line. `bradley.SCREENING` is the family alias.

## Source

- [screening/ScreeningBooleanMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningBooleanMutator.java)
- [screening/ScreeningBody.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningBody.java)
- [screening/ScreeningMutatorFactory.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningMutatorFactory.java)
