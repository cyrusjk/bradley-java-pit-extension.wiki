# bradley.ENV_MISSING

Replaces an environment-variable read with the 'unset' value: `System.getenv(String)` becomes null and `System.getenv()` becomes an empty map.

## Family / when it applies

Family `env`. Matches exactly the static calls `java/lang/System.getenv(Ljava/lang/String;)Ljava/lang/String;` and `java/lang/System.getenv()Ljava/util/Map;`. System properties (`System.getProperty`) and other map reads are not matched.

## What it changes

```java
String path = System.getenv("PATH");
Map<String, String> env = System.getenv();

// after ENV_MISSING
String path = null;
Map<String, String> env = Map.of();
```

## Why it matters / what a survivor tells you

A survivor means missing-environment handling is untested: null checks on a variable, empty-map branches and default/fallback paths are never exercised, or the tests always set the needed variables and never assert the unset alternative. It is the environment-boundary analogue of a lookup returning null, exposing configuration defaults and optional-credential paths that exist but are not covered. Equivalent when the value is unused or only logged.

## Notes

Both rewrites preserve the matched call's stack shape. For the single-key form the key expression has already been evaluated; its value is popped and null pushed. The whole-map form returns the immutable empty `Map.of()`. No STRICT variant; streaming, no buffering.

## Source

- [env/EnvMissingMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/env/EnvMissingMutator.java)
