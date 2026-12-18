# bradley.REMOVE_LAST_VARARG

Drops the last element of an inline trailing array literal at a call site: the array length is decremented and the last element's store block is deleted. `f(a, b, c)` becomes `f(a, b)`, and a single-element literal becomes a zero-length array.

## Family / when it applies

Family `vararg`. Uses the same site predicate as `ADD_LAST_VARARG`: a call whose last argument is an inline trailing array literal (literal length constant before `ANEWARRAY`/`NEWARRAY`, then one store block per element, count matching). Arrays of arrays, nested inline arrays, control flow crossing the array construction and mismatched counts are refused. Applies to both varargs calls and explicit trailing array literals.

## What it changes

```java
log("a", "b");                        // varargs call
accept(new String[]{"a", "b"});       // explicit array form

// after REMOVE_LAST_VARARG
log("a");
accept(new String[]{"a"});

log("only");                          // becomes a zero-length array argument
```

## Why it matters / what a survivor tells you

A survivor means tests do not distinguish a missing trailing argument: boundaries, loops over the argument array and the callee's handling of the last item are untested. It targets dropped final arguments and off-by-one errors. Equivalent when the callee ignores the element or tolerates a shorter array.

## Notes

No STRICT variant: the removal always deletes the last element's store instructions, so the last element's value expression is not evaluated (its side effect is skipped). A single-element literal keeps the array allocation and rewrites the length to 0. Refusals are logged as diagnostics and produce no mutant.

## Source

- [vararg/RemoveLastVarargMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/vararg/RemoveLastVarargMutator.java)
- [frame/VarargMutatorBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/VarargMutatorBase.java)
