# bradley.ADD_LAST_VARARG

Appends one more element to an inline trailing array literal at a call site: the array length is incremented and the last element's store block is duplicated. In a varargs call `f(a, b)`, the callee receives `f(a, b, b)`.

## Family / when it applies

Family `vararg`. Matches any call (static, virtual, interface or special) whose last argument is an array and whose trailing array is built inline: a literal length constant (`ICONST`, `BIPUSH`, `SIPUSH`, `LDC`) immediately before `ANEWARRAY`/`NEWARRAY`, followed by one `DUP`/index/value/store block per element, with the last store directly before the call (only `CHECKCAST` may intervene). The length constant must equal the number of store blocks. This covers both varargs calls and explicit trailing array literals. Arrays of arrays, nested inline arrays, a jump target crossing the array construction, and mismatched length/store counts are refused (with a diagnostic where relevant).

## What it changes

```java
log("a", "b");                        // varargs call
accept(new String[]{"a", "b"});       // same bytecode shape

// after ADD_LAST_VARARG
log("a", "b", "b");
accept(new String[]{"a", "b", "b"});
```

The last element's store block is replayed, so its value expression is evaluated a second time; a side-effecting last argument runs twice.

## Why it matters / what a survivor tells you

A survivor means the tests do not pin the number of trailing arguments — for example they do not check the callee's view of the array length or iterate every element. It targets off-by-one and extra-argument handling. Equivalent if the callee ignores trailing elements or treats duplicates idempotently.

## Notes

No STRICT variant. The array length and index are constant, and the rewrite is frame-neutral. A site whose shape cannot be established yields no mutant; logged diagnostics explain refusals. Depends on the standard varargs / array-literal bytecode shape produced by javac.

## Source

- [vararg/AddLastVarargMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/vararg/AddLastVarargMutator.java)
- [frame/VarargMutatorBase.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/frame/VarargMutatorBase.java)
