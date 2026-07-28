---
$schema: https://straion.com/schemas/rule/v1.json
id: eac0a5bf-ea73-4785-b083-76a4d252bbfg
meta:
  tags:
    - dependencies
provenance:
  updatedBy: <katrin.freihofner@gmail.com>
---

MUST NOT add a dependency without a strong use case.

## Examples

```text kind=violating
Add github.com/valyala/fasttemplate for templating.
```

Fails the use-case test: the standard library `text/template` already covers this.
