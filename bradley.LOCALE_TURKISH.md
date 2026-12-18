# bradley.LOCALE_TURKISH

Replaces `Locale.getDefault()` with a new Turkish (`tr_TR`) locale.

## Family / when it applies

Family `env`. Matches exactly the static call `java/util/Locale.getDefault()Ljava/util/Locale;`. The `getDefault(Locale.Category)` overload, explicit-locale `toLowerCase`/`toUpperCase` and other locale methods are not matched.

## What it changes

```java
String lower = "I".toLowerCase(Locale.getDefault());

// after LOCALE_TURKISH
String lower = "I".toLowerCase(new Locale("tr", "TR"));
```

## Why it matters / what a survivor tells you

A survivor means locale-sensitive logic is untested on a non-default locale. Turkish is the classic case: `I` lowercases to dotless `ı` and `i` uppercases to dotted `İ`, exposing case-mapping bugs and string comparisons or keys built with the default locale. Common examples are case-insensitive comparisons, identifier normalisation and locale-dependent formatting. Equivalent when strings are ASCII-only or the locale is never used downstream.

## Notes

Constructs `new Locale("tr", "TR")`; the matched call has no arguments and one reference result, so the stack is unchanged. Matches only the no-argument `getDefault()`, so callers that pass an explicit locale are deliberately unaffected. No STRICT variant; streaming, no buffering.

## Source

- [env/LocaleTurkishMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/env/LocaleTurkishMutator.java)
