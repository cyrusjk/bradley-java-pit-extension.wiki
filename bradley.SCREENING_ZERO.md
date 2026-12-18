# bradley.SCREENING_ZERO

Replaces the entire body of a numeric method with the type's zero: 0, 0L, 0.0f, 0.0d, the NUL char, or the boxed `valueOf(0)`.

## Family / when it applies

Family `screening`. One mutant per eligible method whose erased return type is `byte`, `short`, `int`, `char`, `long`, `float`, `double`, or boxed `Byte`, `Short`, `Integer`, `Character`, `Long`, `Float`, `Double`. `boolean` is a separate slice (`SCREENING_BOOLEAN`).

## What it changes

```java
int total(Cart cart) {
    return cart.items().stream().mapToInt(Item::price).sum();
}

// after SCREENING_ZERO
int total(Cart cart) {
    return 0;
}
```

## Why it matters / what a survivor tells you

A survivor means the computed numeric result is not asserted: tests may only check the value's presence or type, or inputs make the result zero already. Equivalent when every tested input yields zero (including a method that already returns a constant zero).

## Notes

Boxed returns use `Integer.valueOf(0)` and the corresponding factories; `char` zero is the NUL character. All integer widths compile to `ICONST_0`/`IRETURN`; `long`/`float`/`double` use their own constant push. Whole body replaced; eligibility excludes abstract, native, synthetic, bridge, constructors and static initialisers. One mutant per method; `bradley.SCREENING` is the family alias.

## Source

- [screening/ScreeningZeroMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningZeroMutator.java)
- [screening/ScreeningBody.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningBody.java)
- [screening/ScreeningMutatorFactory.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningMutatorFactory.java)
