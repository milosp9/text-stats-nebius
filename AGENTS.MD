# Build and test
- Install: `pip install -r requirements.txt`
- Run the suite: `pytest`

# Definition of done
- The full suite passes.
- No new function ships without a type hint.
- No new implementation is done until it has tests covering it.

# Guardrails
- Never touch `integrations/` without updating its test file.
- Never create, modify, or delete files under `samples/`; treat them as read-only test fixtures.