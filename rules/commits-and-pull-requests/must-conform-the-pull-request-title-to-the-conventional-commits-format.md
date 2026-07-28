---
$schema: https://straion.com/schemas/rule/v1.json
id: 310bad91-809b-46c6-a8dd-414859067fa4
meta:
  tags:
    - process
provenance:
  updatedBy: <katrin.freihofner@gmail.com>
---

MUST conform the pull request title to the Conventional Commits format.

## Examples

```text kind=violating
Fixed the retry backoff
```

```text kind=compliant
fix: Fixed the retry backoff. Fixes #1234
```
