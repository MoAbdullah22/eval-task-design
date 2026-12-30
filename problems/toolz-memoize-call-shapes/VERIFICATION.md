# Verification

- Repository: `pytoolz/toolz` at `451af60dec590a6010e2babdbf391ea8f815122f`
- Environment: CPython 3.10.12, pytest 9.2.0, Linux
- Commands run from a clean clone of the pinned commit:

| step | command | result |
| --- | --- | --- |
| test patch applies | `git apply test.patch` | applied |
| before the change | `pytest toolz/tests/test_memoize_call_shapes.py` | 5 failed, 10 passed |
| after a reference solution | same | 15 passed |
| project suite | `pytest toolz/tests` | 201 passed, 1 skipped, 1 failed |

The one failure is `toolz/tests/test_package.py::test_has_version`, which reads the installed
distribution metadata. It fails the same way before the change, on a checkout that was never
installed. Deselecting it gives 201 passed, 1 skipped, 0 failed.

The ten tests that pass before the change are the regression guards named `test_regression_`. They
pin the cache-key shapes the rest of the library documents, and they must keep passing.
