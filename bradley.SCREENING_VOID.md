# bradley.SCREENING_VOID

Removes the entire body of a `void` method, leaving an immediate return.

## Family / when it applies

Family `screening`. One mutant per eligible `void` method: non-abstract, non-native, non-synthetic, non-bridge, not a constructor and not a static initialiser. There is no site predicate; every such method is a target.

## What it changes

```java
void save(Order order) {
    repository.store(order);
    audit.log(order);
    order.markSaved();
}

// after SCREENING_VOID
void save(Order order) {
}
```

## Why it matters / what a survivor tells you

A survivor means the method's effects are untested: tests call it but never assert the state change, event, log or exception. This is the strongest screening mutant for side-effecting void methods; if no test catches body removal, the method is effectively unverified. Equivalent when the body is already empty or has no observable effect.

## Notes

Suppresses all internal calls, branches, exceptions and writes; parameters are still evaluated by the caller. Constructors and static initialisers are excluded, so object construction and class initialisation are never emptied. One mutant per eligible method; `bradley.SCREENING` is the family alias.

## Source

- [screening/ScreeningVoidMutator.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningVoidMutator.java)
- [screening/ScreeningBody.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningBody.java)
- [screening/ScreeningMutatorFactory.java](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/src/main/java/bradley/pit/screening/ScreeningMutatorFactory.java)
