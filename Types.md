Boulangerie supports a limited set of types for the purposes of automating and standardizing the serialized representations of caveat predicates.

## Boolean

A simple boolean toggle type.

* Syntax: `true`, `false`
* Notes: recommend `false` confer lower authority, e.g. use `thing-allowed` caveats which confer positive authority as opposed to `thing-denied`

## Binary

Opaque binary blobs.

* Syntax: any sequence of bytes

## DateTime

Date and time type which serializes to the ISO 8601 format.

* Allowed values: any valid [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date/time. 

## Lists (Provisional)

Collections of other types. Lists are only supported for a constrained subset of types. Lists cannot contain other lists.

* Syntax: `<expr1>` `,` `<expr2>` `,` ... `<exprN>` (comma delimited)
* Notes: an empty list is represented as an empty string

