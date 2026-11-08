# Usage

## Basic usage

```python
from even import is_even, is_odd

print(is_even(4))    # True
print(is_even(3))    # False
print(is_odd(3))     # True
print(is_odd(4))     # False
```

## Negatives and zero

The modulo operator in Python is floor-modulo, so parity is correct for
negative numbers **without any special-casing**:

```python
print(is_even(0))    # True
print(is_even(-2))   # True
print(is_even(-3))   # False
print(is_odd(-3))    # True
print(is_odd(-4))    # False
```

| `n`  | `n % 2` | `is_even(n)` |
|------|---------|--------------|
| `4`  | `0`     | `True`       |
| `3`  | `1`     | `False`      |
| `0`  | `0`     | `True`       |
| `-2` | `0`     | `True`       |
| `-3` | `1`     | `False`      |

## Out-of-range inputs

Inputs greater than `MAX_SUPPORTED` raise `ValueError`:

```python
is_even(1_000_000)
# ValueError: The current code only supports n <= 999999.
```

Handle it explicitly:

```python
from even import is_even

try:
    is_even(2_000_000)
except ValueError as e:
    print(e)
    # The current code only supports n <= 999999.
```

## Relying on the invariant

```python
from even import is_even, is_odd

n = 42
assert is_odd(n) == (not is_even(n))   # always true
```

This invariant holds for **every** supported `n`, by construction.

## Filtering a list by parity

```python
from even import is_even

numbers = [1, 2, 3, 4, 5, 6]
evens = [n for n in numbers if is_even(n)]   # [2, 4, 6]
odds  = [n for n in numbers if not is_even(n)]  # [1, 3, 5]
```

## Guarding a boundary in a loop

```python
from even import is_even, MAX_SUPPORTED

for n in range(MAX_SUPPORTED + 2):
    try:
        if is_even(n):
            ...
    except ValueError:
        # handled gracefully at the boundary
        ...
```

## Using `bool` inputs

`bool` is a subclass of `int` in Python:

```python
is_even(True)    # False  (True == 1)
is_even(False)   # True   (False == 0)
```