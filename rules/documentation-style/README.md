---
$schema: https://straion.com/schemas/rule-collection/v1.json
id: ac107862-aae6-4a18-8c42-9340fe2a9886
name: Documentation Style
meta:
  tags:
    - documentation
    - style
provenance:
  updatedBy: <katrin.freihofner@gmail.com>
---

Conventions for writing the markdown documentation under `docs/`.

CI runs the same spelling, broken-link, and lint checks as `make docs-serve` and fails the build on any issue, so these conventions keep docs mergeable as well as readable.
