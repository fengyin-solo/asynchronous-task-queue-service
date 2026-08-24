# Bug reproduction

## Bug
Dispatch pipeline errors leave channels open or blocked, and worker coordination can report completion before the worker exits.

## Trigger
Exercise the producer error, gated worker, consumer error, and collector error paths in sequence.

## Error
`producer output remained open after error`, `coordinator completed before gated worker`, `consumer blocked reporting an unobserved error`, and `collector ignored error and cancellation`.
