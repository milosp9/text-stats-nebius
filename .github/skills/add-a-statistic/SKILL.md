---
name: add-a-statistic
description: Use when asked to add, implement, or wire a new text statistic or report metric, such as counting sentences, average word length, or unique words. Covers the statistic function, report registration, optional CLI flag wiring, and tests; do not load for general refactoring or explanations of existing statistics.
---

# Adding a new statistic

1. Inspect `stats.py`, `report.py`, `cli.py`, and the related tests to follow the existing function, report, and CLI patterns.
2. Add a pure function to `stats.py`. Give every parameter and the return value a type hint, and calculate only from the data passed to the function.
3. Register the statistic in `report.py`’s `STATISTICS` mapping so it appears in the report with the intended key and label.
4. If the requested behavior requires users to enable or configure the statistic with a CLI option, wire that option through `cli.py`. Do not add a flag when the statistic should always appear in the report.
5. Add unit tests under `tests/` for the statistic’s expected results, including relevant edge cases. Add report or CLI tests too if those behaviors changed.
6. Run `pytest` and fix any failures before considering the change complete.