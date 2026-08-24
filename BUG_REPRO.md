# Bug reproduction

## Bug
Stored statistics snapshots share caller-owned slices across model, store, cache, service, and asynchronous aggregation boundaries.

## Trigger
Publish a snapshot, start asynchronous aggregation, then mutate the original and returned slices while aggregation is active.

## Error
The race detector reports a shared read/write, and assertions include `cache retained caller slice: [0 6]` and `async aggregate used mutable caller values`.
