
---
applyTo: "tests/**"
---

# Test conventions

- Tests that need files on disk create them with pytest’s `tmp_path` fixture instead of relying on files in `samples/`.
- Tests may read fixture data from `samples/`, but must never write to that directory.
- Every test asserts an expected value or behavior; tests must not merely verify that no exception is raised.
