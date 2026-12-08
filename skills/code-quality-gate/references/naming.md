# Naming Audit (N1-N8)

R1 says the name tells what the thing is. In the audit, run it as these eight checks, each one pass over every new or renamed identifier (types, classes, functions, methods, variables).

## N1. No quality adjectives
Banned in identifiers: `durable`, `resilient`, `reliable`, `smart`, `enhanced`, `advanced`, `robust`, `safe`, `fast`, `simple`, `generic`, `flexible`, `efficient`, `optimized`, `improved`. They claim a quality instead of naming a thing.

## N2. No pattern suffixes as the whole identity
Flag `...Decorator`, `...Factory`, `...Manager`, `...Helper`, `...Util`, `...Handler`, `...Wrapper`, `...Adapter` when the suffix is all the name says. A suffix that names a role the domain or the repo already uses (`Repository`, `Resolver`, `Mapper`, `Port`, `Service`) is identity, not a pattern label. Check the repo's precedent before flagging.

## N3. No action names for things
A class or type is named for what it is, not for the action it performs. `DomainEventFailoverPublisher` describes a mechanism; name the thing it represents.

## N4. When the mechanism is the identity, argue both sides
Some names are borderline: the mechanism really is what the thing is (`CachedCredentialResolver`, `settleWithoutRetry`). Before concluding, write the case for and against, and search the repo for precedent.

## N5. One concept, one name
Build a table: concept → name used. List the synonyms to search for (`customer` / `client` / `buyer`). Two names for one concept, or one name for two concepts, is a FINDING.

## N6. Generic type parameters carry no `T` prefix
Write `Item`, `Result`, not `TItem`, `TResult`. In a foreign repo that uses the prefix, follow the repo.

## N7. Verb prefixes match the behaviour
`ensure*` throws. `validate*` returns a result. `is*` / `has*` return a boolean. Then the reverse questions: does any function throw without being named `ensure*`? Does any return a boolean without `is*` / `has*`?

## N8. Variables and methods too
Apply N1-N7 to variables and methods, not only to types and classes.
