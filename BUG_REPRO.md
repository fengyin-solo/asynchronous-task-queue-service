# Bug reproduction

## Bug
A successful retry repeats its external effect, then a delayed callback from the first attempt regresses store and cache state to running.

## Trigger
Fail version 1, complete a retry, publish succeeded version 2, then deliver the delayed running callback from version 1.

## Error
`duplicate side effect count = 2, want 1` and `successful retry regressed after delayed callback`.
