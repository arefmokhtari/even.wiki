# API Reference

The module exposes exactly three public names.

| Name            | Kind     | Purpose                                  |
|-----------------|----------|------------------------------------------|
| `is_even(n)`    | function | `True` if `n` is even, `False` otherwise |
| `is_odd(n)`     | function | `True` if `n` is odd, `False` otherwise  |
| `MAX_SUPPORTED` | constant | Inclusive upper bound (default `999999`) |

---

## `MAX_SUPPORTED`

```python
MAX_SUPPORTED = 999999
```

Inclusive upper bound on accepted inputs. Values greater than
`MAX_SUPPORTED` raise a `ValueError`.

- **Type:** `int`
- **Semantics:** inclusive (`n == MAX_SUPPORTED` is valid)

---

## `is_even(n: int) -> bool`

Determine whether an integer is even.

| Parameter | Type  | Description                                         |
|-----------|-------|-----------------------------------------------------|
| `n`       | `int` | Integer to check. Must satisfy `n <= MAX_SUPPORTED`. |

**Returns:** `True` if `n` is even, `False` if `n` is odd.

**Raises:** `ValueError` if `n > MAX_SUPPORTED`.

**Complexity:** O(1) time, O(1) space.

```python
>>> is_even(4)
True
>>> is_even(3)
False
```

---

## `is_odd(n: int) -> bool`

Determine whether an integer is odd.

| Parameter | Type  | Description                                         |
|-----------|-------|-----------------------------------------------------|
| `n`       | `int` | Integer to check. Must satisfy `n <= MAX_SUPPORTED`. |

**Returns:** `True` if `n` is odd, `False` if `n` is even.

**Raises:** `ValueError` if `n > MAX_SUPPORTED`.

**Complexity:** O(1) time, O(1) space.

```python
>>> is_odd(3)
True
>>> is_odd(4)
False
```

> `is_odd` is implemented as the logical complement of `is_even`, so the
> invariant `is_odd(n) == not is_even(n)` holds for every supported `n`.

**See also:** [`is_even`](#is_evenn-int---bool)

---

## Exceptions

| Exception    | Condition           | Message                                       |
|--------------|---------------------|-----------------------------------------------|
| `ValueError` | `n > MAX_SUPPORTED` | `The current code only supports n <= 999999.` |