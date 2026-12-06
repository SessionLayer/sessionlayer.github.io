---
title: validation-error
---

# Problem type: validation-error


`https://sessionlayer.github.io/problems/validation-error`

| | |
|---|---|
| Status | `422` |
| Title | Invalid configuration |
| Meaning | The request is well-formed, but it breaks a rule of the resource: a value out of range, a field required by another field's value, a combination the backend cannot produce, private key material where only a reference is allowed, a decrease of a value that may only grow. |
| `detail` | Names the field and the rule it broke. |
| Retry | Not as is. Correct the request first. |

See the full [problem type catalog](../).
