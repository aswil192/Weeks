File handling lets Python programs persist data on disk, read structured records, and inspect application logs. Using the `with` statement with `open()` guarantees the file descriptor closes automatically—even if an exception occurs mid-block.

The architecture diagram below summarizes file access modes (`r`, `w`, `a`, `x`), `with` context manager lifecycle hooks, and cursor/path operations (`seek()`, `tell()`, `pathlib`).

---
## 1. Reading Files

Always pass `encoding="utf-8"` when opening text files so character decoding stays consistent across operating systems:

- `f.read()` reads the entire file into one `str` (use carefully on very large files).

- `f.readline()` reads a single line at a time, including its trailing `\n`.

- `f.readlines()` returns a `list` of all lines.

- Iterating directly with `for line in f:` streams one line at a time with minimal memory overhead.

```python
with open("notes.txt", "r", encoding="utf-8") as f:
    for line in f:
        clean_line = line.rstrip("\n")
        print(clean_line)
```

---
## 2. Writing Files

Choose your write mode carefully so you do not accidentally wipe existing data:

| **Mode** | **Behavior**     | **If File Exists**           | **If File Missing** |
| -------- | ---------------- | ---------------------------- | ------------------- |
| `"w"`    | Write (truncate) | Overwrites existing contents | Creates a new file  |
| `"a"`    | Append           | Appends new data at the end  | Creates a new file  |
| `"x"`    | Exclusive create | Raises `FileExistsError`     | Creates a new file  |
>Unlike `print()`, `f.write(text)` does **not** append a newline automatically, and `f.writelines(lines)` writes an iterable of strings without adding line breaks.

```python
with open("report.txt", "w", encoding="utf-8") as f:
    f.write("Daily Summary\n")
    f.writelines(["Item A: OK\n", "Item B: OK\n"])

with open("report.txt", "a", encoding="utf-8") as f:
    f.write("Appended footer line\n")
```

---
## 3. CSV Processing

Comma-Separated Values (`.csv`) files store tabular data. Use Python's built-in `csv` module—and always pass `newline=""` to `open()` so line endings are handled properly across platforms.

- `csv.reader` and `csv.writer` work with rows as lists of strings.

- `csv.DictReader` and `csv.DictWriter` map columns to dictionary keys using the header row, making column access explicit and resilient to column reordering.

```python
import csv

with open("sales.csv", "r", encoding="utf-8", newline="") as f:
    reader = csv.DictReader(f)
    totals = []
    for row in reader:
        revenue = float(row["price"]) * int(row["qty"])
        totals.append({"order_id": row["order_id"], "revenue": f"{revenue:.2f}"})

with open("sales_summary.csv", "w", encoding="utf-8", newline="") as f:
    fieldnames = ["order_id", "revenue"]
    writer = csv.DictWriter(f, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(totals)
```

---
## 4. JSON Processing

JSON (`.json`) represents structured, nested data (`dict`, `list`, `str`, `int`/`float`, `bool`, `None`) for APIs and configuration files. Use the `json` module:

- `json.load(file_obj)` parses JSON from an open file into Python objects; `json.loads(s)` parses from a `str`.

- `json.dump(obj, file_obj, indent=2)` writes Python objects to a file; `json.dumps(obj, indent=2)` serializes to a formatted `str`.

```python
import json

config = {
    "service": "billing",
    "retries": 3,
    "enabled": True,
}

with open("config.json", "w", encoding="utf-8") as f:
    json.dump(config, f, indent=2)

with open("config.json", "r", encoding="utf-8") as f:
    loaded = json.load(f)
    print(loaded["service"], loaded["retries"])
```

---
## 5. Log File Handling

Application logs record timestamps, severity levels, and diagnostic context over time:

- **Writing structured logs:** Prefer Python's `logging` module (with `FileHandler` or `RotatingFileHandler`) over raw `print()` so timestamps, log levels (`INFO`, `WARNING`, `ERROR`), and log rotation are built in.

- **Scanning large log files:** Stream line by line (`for line in f:`) and filter for keywords or severity markers (`"ERROR"`, `"Traceback"`) without loading gigabytes into RAM.

```python
import logging
from logging.handlers import RotatingFileHandler

logger = logging.getLogger("app")
logger.setLevel(logging.INFO)

handler = RotatingFileHandler("app.log", maxBytes=1_000_000, backupCount=3, encoding="utf-8")
formatter = logging.Formatter("%(asctime)s [%(levelname)s] %(message)s")
handler.setFormatter(formatter)
logger.addHandler(handler)

logger.info("Service started")

error_count = 0
with open("app.log", "r", encoding="utf-8") as f:
    for line in f:
        if "[ERROR]" in line:
            error_count += 1
```

