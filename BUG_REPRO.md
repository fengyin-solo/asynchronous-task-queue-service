# Bug reproduction

## Bug
A recovered policy build publishes its incomplete draft, and a later healthy policy inherits steps from that draft.

## Trigger
Build `broken` with steps `prepare`, `panic`, then build `healthy` with `prepare`, `commit` and query both names.

## Error
`broken policy remained visible after recovery` and `healthy policy inherited old steps: [prepare prepare commit]`.
