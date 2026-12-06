---
title: idempotency-key-conflict
---

# Problem type: idempotency-key-conflict


`https://sessionlayer.github.io/problems/idempotency-key-conflict`

| | |
|---|---|
| Status | `422` |
| Title | Idempotency-Key reuse conflict |
| Meaning | The `Idempotency-Key` header was already used, within its retention window, for the same method and path with a different request body. The first request's outcome stands and nothing was repeated. |
| `detail` | Says that the key was reused with a different request. |
| Retry | With a new key if this is a new request; with the original body if it is a retry of the first one. |

See the full [problem type catalog](../).
