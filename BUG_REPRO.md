# Bug reproduction

## Bug
Cancelling one delivery still calls the downstream client, while the next fresh delivery inherits the earlier cancellation.

## Trigger
Submit a delivery with an already-cancelled context, then immediately submit another delivery with a fresh context through the same service.

## Error
`cancelled delivery reached downstream with calls [task-cancelled]` and `fresh delivery inherited the cancelled request: context canceled`.
