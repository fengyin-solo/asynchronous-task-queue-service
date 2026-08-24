# Bug reproduction

## Bug
Cancellation does not stop dispatch, retries, or result writes, and shutdown returns while the worker remains active.

## Trigger
Cancel a request before handing work to the dispatcher, then start the retry scheduler and shut down the task group.

## Error
`cancelled worker made 1 downstream calls, want 0`, `retry count grew to 1 after cancellation`, and `shutdown returned before worker stopped`.
