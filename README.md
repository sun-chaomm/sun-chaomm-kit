# sun-chaomm-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m sun_chaomm_kit.cli --help
```

```python
from sun_chaomm_kit.core import SunChaommTool

tool = SunChaommTool()
print(tool)
```

## Layout

```
sun_chaomm_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 sun-chaomm
