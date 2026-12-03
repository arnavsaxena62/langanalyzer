# LangAnalyzer

LangAnalyzer scans a directory and reports how many bytes each file extension uses, with a percentage breakdown — similar to GitHub's language stats.

## Features

- Recursively scans a directory, grouping files by extension
- Reports byte totals, percentages, and overall size
- Configurable ignore list for directories (`.git`, `__pycache__`, `node_modules` by default)
- No runtime dependencies

## Installation

```bash
pip install langanalyzer
```

From source:

```bash
git clone https://github.com/ArnavSaxena62/LangAnalyzer.git
cd LangAnalyzer
pip install .
```

## Usage

```python
from langanalyzer import analyze_directory

result = analyze_directory(".")
```

```python
{
    "sizes": {"js": 5234512, "html": 10243, "css": 2483, "png": 122993},
    "percentages": {"js": 97.47, "html": 0.19, "css": 0.05, "png": 2.29},
    "total_size": 5370231,
}
```

To skip additional directories, pass an ignore list:

```python
result = analyze_directory(
    path=".",
    ignorelist={".git", "node_modules", "build", "dist"},
)
```

## API

### `analyze_directory(path, ignorelist=None)`

| Argument | Type | Description |
| --- | --- | --- |
| `path` | `str` | Root directory to scan. |
| `ignorelist` | `set[str] \| None` | Directory names to skip. Defaults to `{".git", "__pycache__", "node_modules"}`. |

Returns a `dict` with `sizes`, `percentages` (rounded to two decimals), and `total_size` in bytes. Empty directories produce empty `sizes`/`percentages` and `total_size: 0`.

## Contributing

Fork the repository, create a feature branch, and open a pull request:

```bash
git clone https://github.com/ArnavSaxena62/LangAnalyzer.git
cd LangAnalyzer
git checkout -b feature/my-change
```

## License

MIT — see [LICENSE](LICENSE).
