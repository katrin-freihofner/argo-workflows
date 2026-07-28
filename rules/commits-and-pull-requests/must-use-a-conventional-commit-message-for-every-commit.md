---
$schema: https://straion.com/schemas/rule/v1.json
id: 677da2cf-8bfa-4bcb-9dd3-8eff775a0143
meta:
  tags:
    - process
provenance:
  updatedBy: <katrin.freihofner@gmail.com>
---

MUST use a Conventional Commit message for every commit.

## Examples

```bash kind=violating
git commit --signoff -m 'Added a new feature'
```

```bash kind=compliant
git commit --signoff -m 'feat: Added a new feature. Fixes #1234'
```
