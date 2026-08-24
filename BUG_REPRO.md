# Bug reproduction

## Bug
A submission without `payload` is accepted and saved. A following valid submission leaves two saved tasks.

## Trigger
Submit only `queue_id`, then submit the same request with a valid `payload` using the default rules.

## Error
`missing payload reply = ("accepted", <nil>), want rejected error` and `valid payload saved count = 2, want 1`.
