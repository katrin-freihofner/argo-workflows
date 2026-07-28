---
$schema: https://straion.com/schemas/rule/v1.json
id: 017fff39-e86e-4b02-ac18-83c4a2307888
meta:
  tags:
    - process
provenance:
  updatedBy: <katrin.freihofner@gmail.com>
---

MUST run `make pre-commit -B` before committing code and raising a PR.

## Examples

```bash kind=compliant
make pre-commit -B
```

Fixes codegen and lint problems that would otherwise fail the build.
