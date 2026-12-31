# xie-longamy-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m xie_longamy_kit.cli --help
```

```python
from xie_longamy_kit.core import XieLongamyTool

tool = XieLongamyTool()
print(tool)
```

## Layout

```
xie_longamy_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 xie-longamy
