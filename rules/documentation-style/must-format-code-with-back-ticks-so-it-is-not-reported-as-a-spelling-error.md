---
$schema: https://straion.com/schemas/rule/v1.json
id: b4cf838c-0d65-4a1b-a0a2-7f11cbeb5272
meta:
  tags:
    - documentation
    - style
provenance:
  updatedBy: <katrin.freihofner@gmail.com>
---

MUST format code with back-ticks so it is not reported as a spelling error.

## Examples

```markdown kind=violating
Set the workflow.spec.entrypoint field.
```

```markdown kind=compliant
Set the `workflow.spec.entrypoint` field.
```
