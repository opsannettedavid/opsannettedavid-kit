# opsannettedavid-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m opsannettedavid_kit.cli --help
```

```python
from opsannettedavid_kit.core import OpsannettedavidTool

tool = OpsannettedavidTool()
print(tool)
```

## Layout

```
opsannettedavid_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 opsannettedavid
