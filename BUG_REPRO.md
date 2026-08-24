# Bug reproduction

## Bug
A rejected dispatch is retried and written twice. A temporary failure that succeeds on retry still returns the first failure and also writes twice.

## Trigger
Dispatch once with a business rejection, then dispatch another task with a temporary failure followed by success.

## Error
`business rejection calls/writes = 2/2, want 1/0` and `temporary retry result = ("failed", dispatch failed: dispatch temporary), want sent without error`.
