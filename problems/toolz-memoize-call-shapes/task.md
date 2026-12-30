# memoize should accept every call the wrapped function accepts

A memoized function should take the same calls as the function it wraps, and raise for the calls that function would reject. With the default key it does neither.

For a unary function the key is the first positional argument. So after `@memoize def double(x): return x * 2`, a call to `double(x=3)` raises IndexError from inside the wrapper, even though the wrapped function accepts that call happily. The same unary key also answers calls it should refuse: once `double(2)` is cached, `double(2, 999)` returns 4 and `double(2, x=2)` returns 4, where the plain function raises TypeError.

The shape repeats without keywords. With `@memoize def add(x, y)`, `add(1, 2, z=3)` returns the cached 3 instead of raising, because the default key for that function is the argument tuple and the keyword never reaches the cache key.

Keyword calls are supported elsewhere in memoize and there is a test for them, so this reads as an oversight in the fast path rather than a decision. Two callers see it as a wrong answer, which is the bad kind of bug for a cache.

What I would like: the default key checks the call against the wrapped function's signature before it looks in the cache. A call the function rejects raises TypeError, the same error the function itself would raise, and it leaves the cache untouched. A call the function accepts reaches it and is cached as before, whether the arguments are passed by position or by keyword.

Two things must not move. Cache keys for positional calls keep their present shape, because a cache can be pre-seeded by hand and the tuple forms are documented and tested. And an explicit `key=` is still used exactly as given, including the documented trick of a key that ignores a keyword the function does accept.

The tests cover a unary keyword call, a rejected call that would otherwise be a cache hit, a rejected call that leaves the cache alone, and the existing key shapes for positional, defaulted, variadic and pre-seeded cases.
