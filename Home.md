# Bradley mutators

Bradley ships 35 custom PIT mutators in 11 families. Each mutator has its own key, and that key is
what you put in PIT's `mutators` parameter (`mutators=`, `--mutators` on the command line, or
`<mutators>` in the build configuration), comma-separated alongside PIT's own mutators and groups.
The same key names are used by the Bradley annotations (`mutators = {...}` on `@Stake`/`@Survivable`
and `operators = {...}` on `@Mutate`), and family aliases can be selected the same way.

The canonical, generated list is
[docs/mutators.md](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/docs/mutators.md);
do not edit it by hand. Configuration syntax, profiles, named sets and annotations are documented in
[docs/user/usage.md](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/docs/user/usage.md).

The pages below describe each mutator's exact bytecode predicate and rewrite, its before/after shape,
and what a surviving mutant implies.

## vararg (2)

Trailing-array / varargs count perturbation on calls with an inline trailing array literal.

- [[bradley.ADD_LAST_VARARG]] — added a copy of the last varargs argument (one more trailing element)
- [[bradley.REMOVE_LAST_VARARG]] — dropped the last varargs argument (last element of the trailing array)

## env (5)

Environment-boundary substitution: clock, locale, charset and environment variables. Family alias `bradley.ENVIRONMENT` selects all five.

- [[bradley.CHARSET_ASCII]] — replaced the default charset with US-ASCII
- [[bradley.CHARSET_ISO_8859_1]] — replaced the default charset with ISO-8859-1
- [[bradley.CLOCK_EPOCH]] — replaced the current time with the epoch
- [[bradley.ENV_MISSING]] — replaced the environment read with 'unset'
- [[bradley.LOCALE_TURKISH]] — replaced the default locale with Turkish (tr_TR)

## field (2)

Non-static field write removal (`PUTFIELD`), in swap and strict forms.

- [[bradley.FIELD_WRITES]] — removed the write to a non-static field (value and target still evaluated)
- [[bradley.FIELD_WRITES_STRICT]] — removed the write to a non-static field and its value expression

## chain (2)

Removal of owner-returning instance calls (builders and other fluent chains), in swap and strict forms.

- [[bradley.REMOVE_CHAINED_CALL]] — removed a chained method call
- [[bradley.REMOVE_CHAINED_CALL_STRICT]] — removed a chained method call and its argument

## stream (9)

Removal of `java.util.stream.Stream` stages. The swap forms are also selected together by the family alias `bradley.REMOVE_STREAM_STAGE`; the `_STRICT` forms are opt-in separately.

- [[bradley.REMOVE_STREAM_DISTINCT]] — removed the Stream.distinct stage
- [[bradley.REMOVE_STREAM_FILTER]] — removed the Stream.filter stage
- [[bradley.REMOVE_STREAM_FILTER_STRICT]] — removed the Stream.filter stage and its argument
- [[bradley.REMOVE_STREAM_LIMIT]] — removed the Stream.limit stage
- [[bradley.REMOVE_STREAM_LIMIT_STRICT]] — removed the Stream.limit stage and its argument
- [[bradley.REMOVE_STREAM_SKIP]] — removed the Stream.skip stage
- [[bradley.REMOVE_STREAM_SKIP_STRICT]] — removed the Stream.skip stage and its argument
- [[bradley.REMOVE_STREAM_SORTED]] — removed the Stream.sorted stage
- [[bradley.REMOVE_STREAM_SORTED_STRICT]] — removed the Stream.sorted stage and its argument

## predicate (5)

Composition and negation of `java.util.function.Predicate`.

- [[bradley.REMOVE_PREDICATE_AND]] — removed a Predicate.and clause (the right operand no longer applies)
- [[bradley.REMOVE_PREDICATE_NEGATION]] — removed the Predicate negation (negate()/not())
- [[bradley.REMOVE_PREDICATE_OR]] — removed a Predicate.or clause (the right operand no longer applies)
- [[bradley.SWAP_PREDICATE_AND]] — swapped Predicate.and for Predicate.or
- [[bradley.SWAP_PREDICATE_OR]] — swapped Predicate.or for Predicate.and

## screening (5)

Whole-method body replacement with the type's lattice constant. Family alias `bradley.SCREENING` selects all five; the slices are disjoint and each eligible method yields one mutant.

- [[bradley.SCREENING_BOOLEAN]] — replaced the entire body with false
- [[bradley.SCREENING_EMPTY]] — replaced the entire body with an empty value
- [[bradley.SCREENING_NULL]] — replaced the entire body with null
- [[bradley.SCREENING_VOID]] — removed the entire body of the method
- [[bradley.SCREENING_ZERO]] — replaced the entire body with zero

## swap (2)

Argument and quantifier swaps.

- [[bradley.SWAP_ALL_MATCH]] — swapped Stream.allMatch with anyMatch
- [[bradley.SWAP_PARAMS]] — swapped the order of the last two arguments

## reactive (1)

Reactive flattening-combinator swaps on Reactor and RxJava 3.

- [[bradley.SWAP_MAP]] — swapped a reactive map combinator (concatMap/flatMap/switchMap) for another

## akka (1)

Akka Streams flattening-combinator swap, including an arity change.

- [[bradley.SWAP_MAP_AKKA]] — swapped an Akka Streams flattening combinator (flatMapConcat/flatMapMerge) for the other

## mutiny (1)

Mutiny `Multi` flattening-combinator swap.

- [[bradley.SWAP_MAP_MUTINY]] — swapped a Mutiny Multi flattening combinator (flatMap/concatMap) for the other

## Family aliases

- `bradley.SCREENING` — all five screening mutators.
- `bradley.ENVIRONMENT` — all five environment mutators.
- `bradley.REMOVE_STREAM_STAGE` — the five default (swap-form) stream removals; it does not include the `_STRICT` variants.

## Related documentation

- [docs/mutators.md](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/docs/mutators.md) — generated table of keys, families and descriptions.
- [docs/user/usage.md](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/docs/user/usage.md) — configuring `mutators`, profiles, named mutation sets, annotations and report output.
- [Getting started](https://github.com/cyrusjk/bradley-java-pit-extension/blob/main/docs/user/getting-started.md) — adding Bradley to a project and running it.
