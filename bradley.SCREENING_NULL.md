# bradley.SCREENING_NULL

Replaces the entire body of a method with `null` for every reference return type not in the boolean, numeric or empty-instance slices, including arrays and user-defined types.

## Family / when it applies

Family `screening`. One mutant per eligible method. Its erased return type is `java.lang.Boolean`, a boxed numeric, a null-convention reference type or an array; arrays are classified in this slice, so an array-returning method returns null rather than an empty array.

## What it changes

```java
User find(long id) {
    return repository.byId(id);
}

// after SCREENING_NULL
User find(long id) {
    return null;
}

String[] names() {
    return computeNames();
}
// after SCREENING_NULL
String[] names() {
    return null;
}
```

## Why it matters / what a survivor tells you

A survivor means null handling is untested: callers never see a null result, or tests do not assert the found value at all. It targets null-versus-empty confusion and unchecked dereferences. Equivalent when the method already returns null on every tested path, or the result is never observed.

## Notes

Eligibility: non-abstract, non-native, non-synthetic, non-bridge, not a constructor or static initialiser. The whole body is replaced, so validation, exceptions and side effects are skipped. One mutant per eligible method; `bradley.SCREENING` is the family alias.

## Source

- [screening/ScreeningNullMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningNullMutator.java)
- [screening/ScreeningBody.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningBody.java)
- [screening/ScreeningMutatorFactory.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningMutatorFactory.java)
