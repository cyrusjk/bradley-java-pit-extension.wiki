# bradley.CHARSET_ISO_8859_1

Replaces a call to `Charset.defaultCharset()` with `StandardCharsets.ISO_8859_1`.

## Family / when it applies

Family `env`. Matches exactly the static call `java/nio/charset/Charset.defaultCharset()Ljava/nio/charset/Charset;`. Other charset calling forms and explicit-charset overloads are untouched.

## What it changes

```java
byte[] bytes = text.getBytes(Charset.defaultCharset());

// after CHARSET_ISO_8859_1
byte[] bytes = text.getBytes(StandardCharsets.ISO_8859_1);
```

## Why it matters / what a survivor tells you

A survivor means default-charset behaviour is untested: the JVM default charset is platform-dependent before Java 18 and UTF-8 from Java 18 onwards. Substituting ISO-8859-1 exposes code that silently assumes the default, especially for characters above U+007F (Latin-1 maps 0x80-0xFF to accented characters, not UTF-8 bytes). Equivalent when tested input is ASCII-only.

## Notes

No STRICT variant; same stack effect as the matched call and it streams without buffering. Only a direct `Charset.defaultCharset()` call in the mutated code is rewritten; `String.getBytes()` with no argument is a different call site. Both charset operators can be selected independently, and when both run at one site they register distinct mutants.

## Source

- [env/CharsetIso88591Mutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/env/CharsetIso88591Mutator.java)
