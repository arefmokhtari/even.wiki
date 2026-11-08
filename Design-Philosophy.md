# Design Philosophy

`even` follows five principles. Every contribution should preserve them.

## 1. Correctness first

Parity is a mathematical property; it must be computed with a
mathematically well-defined operator. This module uses Python's `%`
(floor modulo), which gives correct results for positive, negative, and
zero inputs without special-casing.

```python
-3 % 2   # 1, not -1 — so n % 2 == 0 is correct for negatives
```

## 2. Constant-time by default

Each check is a single arithmetic operation followed by a comparison.
**No loops, no allocations, no unnecessary branching.** Performance is
O(1) for every supported input.

## 3. Fail fast, fail clearly

Invalid inputs are rejected explicitly with a `ValueError`, never silently
mishandled. The error message includes the supported bound, so failures
are easy to diagnose.

```text
ValueError: The current code only supports n <= 999999.
```

## 4. One source of truth

`is_odd` derives from `is_even`:

```python
def is_odd(n: int) -> bool:
    ...
    return not is_even(n)
```

There is exactly one place where parity logic lives, so there is exactly
one place it could ever be wrong. The invariant
`is_odd(n) == not is_even(n)` is guaranteed by construction.

## 5. Self-documenting code

Type hints and docstrings are part of the contract, not an afterthought.
Every public function has a full NumPy-style docstring and at least one
doctest.

---

## Why not just `n % 2`?

The naive approach is fine for a throwaway script. This module is for code
you intend to **keep, review, and rely on**.

| Aspect                 | Naive `n % 2`       | `even`                     |
|------------------------|---------------------|----------------------------|
| Correct for negatives  | ✅ (if you know `%`) | ✅ guaranteed & documented |
| Single source of truth | ❌ duplicated logic  | ✅ `is_odd` delegates      |
| Explicit contract      | ❌                   | ✅ type hints + docstrings |
| Boundary validation    | ❌ silent            | ✅ loud `ValueError`       |
| Consistency invariant  | ❌ accidental        | ✅ enforced by construction |
| Self-documenting       | ❌                   | ✅ doctests included       |
| Dependencies           | none                | none                       |

---

## Performance

| Operation    | Time | Space | Notes                         |
|--------------|------|-------|-------------------------------|
| `is_even(n)` | O(1) | O(1)  | one modulo + one comparison   |
| `is_odd(n)`  | O(1) | O(1)  | one negation + one delegation |
| Range check  | O(1) | O(1)  | one comparison                |