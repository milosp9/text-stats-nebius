---
applyTo: "integrations/**"
---

- Every external HTTP call in this folder is wrapped in our @with_retry decorator.
- Never log a third-party API key, even at debug level.
- Tests here must mock the external call — never hit a real API.