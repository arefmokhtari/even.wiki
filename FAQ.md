# FAQ

### Why not just use `n % 2` directly?

You can — but this module adds an explicit contract, a validated range,
clear error messages, and a guaranteed relationship between `is_even` and
`is_odd`. That is the difference between a one-liner and a dependable
utility.

### Why is there a `MAX_SUPPORTED` limit?

To make the supported domain explicit and to reject out-of-range inputs
loudly instead of allowing undefined or unsafe behavior.

### Does `is_odd` re-implement parity logic?

No. It delegates to `is_even` and negates the result, guaranteeing
consistency by construction:

```python
def is_odd(n: int) -> bool:
    ...
    return not is_even(n)
```

### Is it fast enough for hot loops?

Yes — both checks are O(1) with a single arithmetic operation. The only
overhead compared to a raw `n % 2` is the boundary check, which is one
comparison.

### Does it work with `bool` inputs?

`bool` is a subclass of `int` in Python, so `is_even(True)` returns
`False` and `is_even(False)` returns `True`. This is consistent with
Python's own semantics.

### Can I extend `MAX_SUPPORTED`?

Yes — it is a module-level constant. But if you change it, re-run the
doctests and the invariant tests to confirm the contract still holds.

### How do I run the tests?

```bash
pytest
```

Or just the doctests:

```bash
pytest --doctest-modules even.py
```

### How do I contribute?

See [CONTRIBUTING.md](https://github.com/arefmokhtari/even/blob/main/CONTRIBUTING.md).

### Where can I report a bug?

Open an issue at
<https://github.com/arefmokhtari/even/issues>.