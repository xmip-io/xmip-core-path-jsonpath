# xmip-core-path-jsonpath

JSONPath path technology: RFC 9535 queries over a JSON (JavaScript Object
Notation) Stream — child,
descendant, index, slice, wildcard and filter selectors — the first match read,
every match written, for promote, demote, route and process. A technology of
[xmip-core-path](https://github.com/xmip-io/xmip-core-path).

`JsonPathLanguage` is the `PathLanguage` for the language `jsonpath`: a query compiles once, and the JSON a Message carries is parsed once for every JSON path reading it.

A query is read through `xmip-core-library-codec`'s character reader. Blank
space is the four ASCII (American Standard Code for Information Interchange)
characters RFC 9535 names, and a member name takes every character outside
ASCII, as its `name-char` does. A write into a query that selects nothing is
refused: demote names a place, it does not invent one.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
