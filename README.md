# webamandakkf-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m webamandakkf_kit.cli --help
```

```python
from webamandakkf_kit.core import WebamandakkfTool

tool = WebamandakkfTool()
print(tool)
```

## Layout

```
webamandakkf_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 webamandakkf
