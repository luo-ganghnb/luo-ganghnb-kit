# luo-ganghnb-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m luo_ganghnb_kit.cli --help
```

```python
from luo_ganghnb_kit.core import LuoGanghnbTool

tool = LuoGanghnbTool()
print(tool)
```

## Layout

```
luo_ganghnb_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 luo-ganghnb
