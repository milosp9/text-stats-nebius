# Copilot instructions

- All API responses use our standard error envelope.
- Every new implementation must be accompanied by unit tests; no new logic ships without a test in the tests folder.
- Every new function has type hints for all parameters and its return value.
- Every new logic change has a unit test under `tests/`.
- File-reading code belongs in `io_utils.py`.
- Statistics modules operate only on data passed to them and do not read files.
