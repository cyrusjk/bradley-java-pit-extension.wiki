# bradley.SWAP_PARAMS

Exchanges the values of the last two arguments of a method call when both have the same erased, single-slot type. The call descriptor and the evaluation order of argument expressions are unchanged.

## Family / when it applies

Family `swap`. Owner-agnostic: matches any static or instance call with at least two arguments whose last two erased types are equal and one slot wide (`long`/`double` are excluded). For calls with more than two arguments only the last two are exchanged. Built-in commutative callees are skipped (`Math.max`/`Math.min` per overload, `Objects.equals(Object, Object)`), plus any callee listed in `META-INF/bradley/commutative.txt` on the classpath (one `owner.name descriptor` entry per line). A call whose last two argument expressions are byte-for-byte identical (`f(x, x)`) is also skipped, compared within a bounded 256-instruction lookbehind window.

## What it changes

```java
String key = makeKey(userName, accountId);
// after SWAP_PARAMS
String key = makeKey(accountId, userName);

foo(int x, String y);   // differently typed: no mutant
foo(x, x);              // same expression at both positions: no mutant
```

## Why it matters / what a survivor tells you

A survivor means argument order is untested where the callee is order-sensitive (subtraction, formatting, key building, comparisons, permission checks). Swapping equal-typed arguments exposes tests that pass symmetric values or do not assert the mapping. Equivalent for a commutative callee missing from the skip list; add such callees to `META-INF/bradley/commutative.txt`.

## Notes

Argument expressions are evaluated in the original order; only the two values on the stack are exchanged immediately before the call by a single `SWAP` instruction. Requires a known operand-stack shape: a method whose stack shape cannot be established yields no mutants and one warning. An argument expression longer than the 256-instruction lookbehind window degrades to emitting the swap rather than proving the expressions identical.

## Source

- [swap/SwapParamsMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/swap/SwapParamsMutator.java)
- [frame/SwapParamsBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/SwapParamsBase.java)
- [frame/CommutativeMethods.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/CommutativeMethods.java)
