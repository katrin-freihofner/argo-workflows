---
$schema: https://straion.com/schemas/rule/v1.json
id: cf0e4dae-9f5d-40ef-872c-f3715780dbe1
meta:
  tags:
    - process
provenance:
  updatedBy: <katrin.freihofner@gmail.com>
---

MUST sign off every commit.

## Examples

```bash kind=violating
git commit -m 'fix: Fixed broken thing. Fixes #1234'
```

```bash kind=compliant
git commit --signoff -m 'fix: Fixed broken thing. Fixes #1234'
```
