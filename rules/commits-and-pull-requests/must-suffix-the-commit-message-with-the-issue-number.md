---
$schema: https://straion.com/schemas/rule/v1.json
id: e25b3bbe-9375-40b3-be83-4d9ed54aa62e
meta:
  tags:
    - process
provenance:
  updatedBy: <katrin.freihofner@gmail.com>
---

MUST suffix the commit message with the issue number.

## Examples

```bash kind=compliant
git commit --signoff -m 'fix: Fixed broken thing. Fixes #1234'
```
