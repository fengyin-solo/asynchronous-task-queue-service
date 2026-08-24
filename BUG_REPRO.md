# Bug reproduction

## Bug
A failed replay batch returns success after exhausting its resource pool, while two payloads and two success audits remain committed.

## Trigger
Replay the payload sequence `first`, `second`, `bad` with a resource limit of two.

## Error
`batch error = <nil>, want invalid replay payload`, `failed batch committed 2 payloads, want 0`, and `failed batch published 2 success audits, want 0`.
