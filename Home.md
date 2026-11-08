# even — Parity Utilities

Welcome to the **even** wiki!

`even` is a small, self-contained Python module for determining the parity
(evenness/oddness) of integers. It is correct, O(1), safe, and internally
consistent by design.

## Quick links

- [Installation](Installation)
- [Usage](Usage)
- [API Reference](API-Reference)
- [Design Philosophy](Design-Philosophy)
- [FAQ](FAQ)

## At a glance

```python
from even import is_even, is_odd

is_even(4)   # True
is_even(3)   # False
is_odd(3)    # True
is_odd(4)    # False