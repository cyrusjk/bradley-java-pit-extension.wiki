# bradley.FIELD_WRITES_STRICT

Removes the write to a non-static field and deletes the instructions that produced the value, so a side-effecting value expression is not evaluated. The target (object) expression still runs; a `final` field keeps a default-valued write.

## Family / when it applies

Family `field`. Matches every `PUTFIELD`, as `FIELD_WRITES` does, but requires the value expression to be one contiguous instruction range. The site is refused (no mutant, one warning logged) when the value spans a jump target, when it starts on a DUP/SWAP shuffle (a shared value in a chained assignment such as `this.x = this.y = v`), or when the value expression itself contains a `PUTFIELD` (a nested or sibling write). `PUTSTATIC` is never matched.

## What it changes

```java
count = next();

// after FIELD_WRITES:      next() runs, its result is discarded, count unchanged
// after FIELD_WRITES_STRICT: next() is never called, count unchanged

// chained assignment: this.x = this.y = v   -> refused (value is shared)
```

## Why it matters / what a survivor tells you

A survivor means tests do not assert the field's new value, the value expression's side effect, or both. The strict form isolates dependency of observable effects on the write: a test that only passes because the value expression runs is flagged. A refused site leaves no mutant and logs why, so absence of a mutant there is not a pass.

## Notes

Deletes only the value instructions; the target object is preserved. For a `final` field a default constant is pushed and the `PUTFIELD` is kept, still without evaluating the original value expression. Refusals are logged on the `bradley.pit` channel with class, method and reason. Streaming with a bounded window over the value expression.

## Source

- [field/FieldWritesStrictMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/field/FieldWritesStrictMutator.java)
- [frame/RemoveFieldWriteBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveFieldWriteBase.java)
