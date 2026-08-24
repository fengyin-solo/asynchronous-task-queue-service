# Bug reproduction

## Bug
Accepting a second payload batch overwrites the first response, its cached value, and its deferred export.

## Trigger
Accept `alpha` as the first batch, retain its response for export, then accept `bravo` before reading the first batch again.

## Error
`first response changed after second batch: "bravo"`, with the cache and deferred export also containing `bravo`.
