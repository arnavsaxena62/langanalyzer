# 📊 LangAnalyzer

**LangAnalyzer** is a simple Python library that scans any project folder, calculates **file sizes by extension**, and gives you a **percentage breakdown** — similar to GitHub's language stats.

---

## 🚀 Features

- 🔹 Recursively scans all files in a given directory  
- 🔹 Groups files by **extension**  
- 🔹 Calculates **total size** per extension  
- 🔹 Shows **percentage breakdown**  
- 🔹 Supports **ignore lists** (e.g., `.git`, `node_modules`)  
- 🔹 Lightweight and dependency-free  

---

## 📦 Installation


```bash
pip install langanalyzer
```

Or install from source:

```bash
git clone https://github.com/ArnavSaxena62/LangAnalyzer.git
cd LangAnalyzer
pip install .
```

---

## 🛠️ Usage

### **Basic Example**

```python
from langanalyzer import analyze_directory
import pprint

result = analyze_directory("/path/to/project")

pprint.pprint(result)
```

**Sample Output:**

```python
{
    'sizes': {
        'js': 5234512,
        'html': 10243,
        'css': 2483,
        'png': 122993
    },
    'percentages': {
        'js': 92.13,
        'html': 0.18,
        'css': 0.04,
        'png': 7.65
    },
    'total_size': 5360231
}
```

---

### **With Custom Ignore List**

```python
result = analyze_directory(
    path="/path/to/projects",
    ignorelist={".git", "node_modules", "__pycache__"}
)
pprint.pprint(result)
```

---

## 📚 How to use?

### **`analyze_directory(path, ignorelist=None)`**

Scans a directory recursively and returns file size stats.

| Parameter    | Type  | Default                   | Description                |
| ------------ | ----- | ------------------------- | -------------------------- |
| `path`       | `str` | **Required**              | The root directory to scan |
| `ignorelist` | `set` | `{".git", "__pycache__", "node_modules"}` | Folders to skip |

**Returns** → `dict`

```python
{
    "sizes": {"js": 5234512, "html": 10243, "css": 2483},
    "percentages": {"js": 92.13, "html": 0.18, "css": 0.04},
    "total_size": 5360231
}
```

---

## 🧩 Project Structure

```
LangAnalyzer/
├── langanalyzer/
│   ├── __init__.py
│   └── core.py
├── README.md
├── LICENSE
└── pyproject.toml
```

---

## 🤝 Contributing

Contributions are welcome!

1. **Fork** the repository
2. **Create** a feature branch
3. **Commit** your changes
4. **Push** and open a **Pull Request**

```bash
git clone https://github.com/ArnavSaxena62/LangAnalyzer.git
cd LangAnalyzer
git checkout -b feature/new-feature
```

---

## 📜 License

This project is licensed under the **MIT License** — free to use, modify, and distribute.
See [LICENSE](LICENSE) for details.

---

