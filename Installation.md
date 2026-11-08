# Installation

## Requirements

- Python **3.8+**
- No third-party runtime dependencies

## Install from source (editable)

```bash
git clone https://github.com/arefmokhtari/even.git
cd even
python -m venv .venv
source .venv/bin/activate   # on Windows: .venv\Scripts\activate
pip install -e .
```

## Install with dev dependencies

For running tests, linting, and type checking:

```bash
pip install -e ".[dev]"
```

This installs `pytest`, `hypothesis`, `ruff`, and `mypy`.

## Install from PyPI

> ⚠️ Not yet published. Once published, this will be:
>
> ```bash
> pip install even
> ```

## Verify the installation

```python
from even import is_even, is_odd, MAX_SUPPORTED

assert is_even(4) is True
assert is_odd(3) is True
assert MAX_SUPPORTED == 999999

print("Installation OK")
```

## Troubleshooting

**`ModuleNotFoundError: No module named 'even'`**
Make sure you ran `pip install -e .` from the repository root (the folder
containing `pyproject.toml`), and that your virtual environment is active.

**`ValueError: The current code only supports n <= 999999.`**
This is expected behavior for out-of-range inputs. See
[Usage](Usage#out-of-range-inputs) for how to handle it.