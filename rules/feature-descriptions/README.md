---
$schema: https://straion.com/schemas/rule-collection/v1.json
id: 9cbe98ca-6811-4c28-91ed-16d7f451e717
name: Feature Descriptions
meta:
  tags:
    - documentation
    - process
provenance:
  updatedBy: <katrin.freihofner@gmail.com>
---

Requirements for the feature description files in `.features` that drive generated release notes.

Applies whenever a pull request adds a new feature; `make pre-commit` validates these files, so a malformed or missing entry fails the build.
