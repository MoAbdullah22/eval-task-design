# Engineering evaluation tasks

Original, unsolved engineering problems, published as a portfolio of task design.

Each problem takes a real open-source repository, pins it at a commit, and asks for one change a
maintainer would plausibly accept. What ships is the statement and the tests that decide whether the
change is right, and nothing else: no solution, no hints, no notes about how hard it turned out to be.

| problem | repository | language | what it asks for |
| --- | --- | --- | --- |
| [registered constraints](problems/edyn-registered-constraints/) | `xissburg/edyn` at `e1d9820a` | C++17 | let an application register its own constraint types and solve them like the built-in ones |
| [memoize call shapes](problems/toolz-memoize-call-shapes/) | `pytoolz/toolz` at `451af60d` | Python | make `memoize` accept every call the wrapped function accepts, and raise for the rest |
| [integer subclasses](problems/tabulate-int-subclasses/) | `astanin/python-tabulate` at `68229383` | Python | stop formatting `int` subclasses, `IntEnum` included, as floats |

A solved task is a tutorial. The interesting part of evaluation design is the part before an answer
exists: the statement, the traps, and the tests that turn a claim about difficulty into something you
can check. That is what is here.

## What is in a problem folder

- `task.md` is the statement, written as an issue in the repository's own voice.
- `test.patch` is the tests, as a diff against the pinned commit. It applies with `git apply`.
- `Dockerfile` builds the environment from a public base image with pinned dependencies.
- `BASE_COMMIT.txt` is the repository URL and the exact commit.
- `VERIFICATION.md` records what was run and what came out.

## Verification

Every problem ships with the commands that were run and the numbers that came back, and nothing
stronger than that.

The two Python problems were verified end to end on a clean clone of the pinned commit: the test patch
applies, the new tests fail before the change, a reference solution makes them pass, and the project's
own suite still passes. The C++ problem was checked as far as this environment allows, which is that
the patch applies cleanly at the pinned commit and that every API name the statement pins exists
there; its suite needs a full CMake build and was not executed here.

The reference solutions are not published. Each was written and run to prove the tests are passable,
then kept out of this repository.

## Running one

```sh
git clone https://github.com/pytoolz/toolz && cd toolz
git checkout 451af60dec590a6010e2babdbf391ea8f815122f
git apply /path/to/test.patch
python -m pytest toolz/tests/test_memoize_call_shapes.py -q
```

The Dockerfile does the same thing from a pinned base image, so the result does not depend on the
machine.

## Method

[METHOD.md](METHOD.md) is the reasoning behind the design: where difficulty comes from, why a trap
has to sit on its own axis, why an unstated constant makes a test unfair, and how to write tests that
measure behaviour rather than implementation.

## Status

The problems here are drafts I wrote and never submitted anywhere. Nothing in this repository records
a result, a score or a review, because none exists.

## Licence

MIT, see [LICENSE](LICENSE). Each problem is a diff against an upstream project that keeps its own
licence, named in that problem's `BASE_COMMIT.txt`.
