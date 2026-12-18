# bradley.CHARSET_ASCII

Replaces a call to `Charset.defaultCharset()` with `StandardCharsets.US_ASCII`.

## Family / when it applies

Family `env`. Matches exactly the static call `java/nio/charset/Charset.defaultCharset()Ljava/nio/charset/Charset;`. Calls that pass an explicit charset, and other charset-related methods, are untouched.

## What it changes

```java
byte[] bytes = text.getBytes(Charset.defaultCharset());

// after CHARSET_ASCII
byte[] bytes = text.getBytes(StandardCharsets.US_ASCII);
```

## Why it matters / what a survivor tells you

A survivor means charset-sensitive behaviour is untested: non-ASCII characters cannot round-trip under US-ASCII, so behaviour that depends on the platform default charset is exposed. A test that encodes or decodes non-ASCII text kills it. The default charset is platform-dependent before Java 18 and UTF-8 from Java 18 onwards. Equivalent if all tested input is ASCII-only.

## Notes

No STRICT variant; the substitution has the same stack effect as the matched call (no arguments, one reference result) and streams without buffering. Only a direct `Charset.defaultCharset()` call in the mutated code is rewritten; `String.getBytes()` with no argument, for example, is a different call site and is not matched.

## Source

- [env/CharsetAsciiMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/env/CharsetAsciiMutator.java)
