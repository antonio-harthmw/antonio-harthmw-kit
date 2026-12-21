# antonio-harthmw-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m antonio_harthmw_kit.cli --help
```

```python
from antonio_harthmw_kit.core import AntonioHarthmwTool

tool = AntonioHarthmwTool()
print(tool)
```

## Layout

```
antonio_harthmw_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 antonio-harthmw
