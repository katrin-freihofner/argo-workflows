---
$schema: https://straion.com/schemas/rule/v1.json
id: 2914f0ec-c71f-4606-a9b4-2e60a6b0038b
meta:
  tags:
    - testing
provenance:
  updatedBy: <katrin.freihofner@gmail.com>
---

SHOULD include either unit or e2e tests with every change.

## Examples

```text kind=compliant
test/e2e/functional_test.go: added TestRetryBackoff covering the new backoff branch
```

Changes without either unit or e2e tests are unlikely to be accepted.
