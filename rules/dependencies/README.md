---
$schema: https://straion.com/schemas/rule-collection/v1.json
id: 9feb79f8-8c51-4e53-87e5-40d24ff62568
name: Dependencies
meta:
  tags:
    - dependencies
    - security
provenance:
  updatedBy: <katrin.freihofner@gmail.com>
---

Criteria a new third-party dependency must satisfy before it is added.

Dependencies increase the risk of security issues and carry on-going maintenance costs, so each candidate is judged against all four tests; failing any one means the dependency is not added.
