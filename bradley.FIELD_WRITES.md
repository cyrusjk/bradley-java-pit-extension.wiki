# bradley.FIELD_WRITES

Removes the write to a non-static field (`PUTFIELD`), leaving the field at its prior value while still evaluating the value and target expressions.

## Family / when it applies

Family `field`. Matches every `PUTFIELD` instruction. `PUTSTATIC` (static fields) is not matched. The target object expression always runs; under this swap form the value expression is evaluated and then discarded. If the field is `final`, the write is kept but the written value is replaced by the field type's default.

## What it changes

```java
class Counter {
    private int count;
    void set() {
        count = 42;
    }
}

// after FIELD_WRITES: the field keeps its prior value
// 42 is computed and discarded

// with a side-effecting value:
count = next();   // next() still runs; nothing is stored
```

## Why it matters / what a survivor tells you

A survivor means tests do not depend on this write: they never read the field, overwrite it before reading, or only assert the old value. It targets state changes (domain objects, caches, flags) that tests should pin. Equivalent when the write is never read or is always overwritten before any read.

## Notes

For a `final` field, removing the write would break definite assignment, so the `PUTFIELD` stays and a default value (0, false or null) is pushed instead; the mutation description reads 'replaced the value written to <field> with its default'. Finality is read from the owner class's `ACC_FINAL` field flag via its bytes; an unresolvable owner is treated as non-final. The swap rewrite pops the value and receiver inline and never buffers. The strict variant is `FIELD_WRITES_STRICT`.

## Source

- [field/FieldWritesMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/field/FieldWritesMutator.java)
- [frame/RemoveFieldWriteBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/RemoveFieldWriteBase.java)
