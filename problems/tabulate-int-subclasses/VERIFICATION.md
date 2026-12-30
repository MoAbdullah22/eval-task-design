# Verification

- Repository: `astanin/python-tabulate` at `682293839dec75fc27def8b5241f649208476a38`
- Environment: CPython 3.10.12, pytest 9.2.0, Linux
- Commands run from a clean clone of the pinned commit:

| step | command | result |
| --- | --- | --- |
| test patch applies | `git apply test.patch` | applied |
| before the change | `pytest test/test_int_subclasses.py` | 4 failed, 6 passed |
| after a reference solution | same | 10 passed |
| project suite | `pytest test` | 451 passed, 2 skipped |

The six tests that pass before the change are the regression guards named `test_regression_`. They
pin the cases that must not move, and they must keep passing.
