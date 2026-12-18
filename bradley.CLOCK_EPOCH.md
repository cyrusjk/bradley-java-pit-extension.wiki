# bradley.CLOCK_EPOCH

Replaces a current-time read with the epoch boundary (1970-01-01T00:00:00Z), using a type-correct constant for each supported call.

## Family / when it applies

Family `env`. Matches these exact static calls and constructors:
- `System.currentTimeMillis()` and `System.nanoTime()` -> `0L`
- `Instant.now()`, `LocalDate.now()`, `LocalTime.now()`, `LocalDateTime.now()`, `OffsetDateTime.now()`, `OffsetTime.now()`, `ZonedDateTime.now()`, `Year.now()`, `YearMonth.now()` (no-argument overloads only)
- `Clock.systemUTC()` and `Clock.systemDefaultZone()` -> `Clock.fixed(Instant.EPOCH, ZoneOffset.UTC)`
- `new Date()` and `new Date(long)` -> `new Date(0L)`
- `Calendar.getInstance()` and `new GregorianCalendar()` -> `new GregorianCalendar(1970, 0, 1)`

Overloads taking an explicit `Clock` or zone, and user methods named `now`, are not matched. Constructor sites match only `new` expressions, never `super()`/`this()`.

## What it changes

```java
Instant stamp = Instant.now();
Date created = new Date();
long nanos = System.nanoTime();
LocalDate today = LocalDate.now();

// after CLOCK_EPOCH
Instant stamp = Instant.EPOCH;
Date created = new Date(0L);
long nanos = 0L;
LocalDate today = LocalDate.ofEpochDay(0);
```

## Why it matters / what a survivor tells you

A survivor means time dependence is not asserted: tests do not distinguish the real clock from the epoch. This exposes date/time-dependent logic (expiry, staleness, ordering, formatting) and tests whose expectations are too loose to notice the change. Equivalent for code that never observes the value or only checks its type.

## Notes

The epoch for zone-based types is built from `Instant.EPOCH` and `ZoneOffset.UTC`; `Calendar`/`GregorianCalendar` substitutions use the JVM default time zone. `nanoTime()` becomes `0L` (zero, not a converted epoch). Each matched site yields one mutant; no STRICT variant; no buffering and the stack shape is preserved per call.

## Source

- [env/ClockEpochMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/env/ClockEpochMutator.java)
