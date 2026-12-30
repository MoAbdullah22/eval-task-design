# Integer subclasses are formatted as floats

A column of integers is formatted as integers, and a column of floats with `floatfmt`. Values whose type subclasses `int` fall through that check and land on the float side, so they are printed with `floatfmt` and `intfmt` never reaches them.

```python
from enum import IntEnum
from tabulate import tabulate

class MyInt(int):
    pass

class Color(IntEnum):
    RED = 1
    GREEN = 2

print(tabulate([[MyInt(1)], [Color.GREEN], [3]], floatfmt=".2f", tablefmt="plain"))
```

prints `1.00`, `2.00`, `3.00`. I expect `1`, `2`, `3`. The plain int is dragged along because the column is typed float, so one subclass in a column changes how every integer in that column is printed.

The cause is the integer check comparing the exact type, so a subclass fails it and then passes the numeric check. Anything that subclasses `int` should count as an integer: `IntEnum` members, small wrappers around an int, sentinel subclasses. `bool` subclasses `int` as well, and it is already recognised before the integer check, so it must keep rendering as `True` and `False`.

Nothing else should shift. Strings that look like integers still parse as integers. `Decimal` is not an integer and stays on the float path. A column that genuinely mixes integers with floats is still typed float, and `floatfmt` still applies to the whole column, because that is what a mixed column means.

The tests cover an `IntEnum` column, an `int` subclass column, a column mixing both with a plain int, `intfmt` reaching subclass values, and the cases above that must not change.
