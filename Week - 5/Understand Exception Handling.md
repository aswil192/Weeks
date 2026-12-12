
Exception handling lets Python scripts fail gracefully, diagnose unexpected states, record actionable diagnostics, and recover or clean up resources instead of crashing silently or leaving half-written data behind.

The diagram below traces how control moves through `try`, `except`, `else`, and `finally` depending on whether an exception is raised.

![Pasted image 20261212161538.png](extra/Pasted%20image%2020261212161538.png)

How a `finally` block runs on both paths before cleanup finishes.

![Pasted image 20261212161559.jpg](extra/Pasted%20image%2020261212161559.jpg)

---
## 1. Error Handling

Errors in Python generally fall into two broad buckets:

- **Syntax errors (`SyntaxError`):** Raised at parse time when code violates Python's grammar (such as a missing colon `:` or mismatched parentheses). The script cannot run until fixed.

- **Exceptions (runtime errors):** Raised while a valid program is running when an operation cannot completeâ€”for example, `ZeroDivisionError`, `ValueError`, `TypeError`, `KeyError`, `IndexError`, or `FileNotFoundError`.

Distinguish **bugs** (logic mistakes or invalid assumptions that you should fix in code) from **expected runtime failures** (missing files, malformed external input, network timeouts) that your script should catch, report, or handle intentionally.

---
## 2. `try`-`except` Blocks

Wrap risky operations in `try` and catch **specific** exception types in `except` rather than swallowing everything with a bare `except:`:

- **`except SpecificError as exc:`** handles a targeted exception and binds the exception instance to `exc` for inspection or logging.

- **Multiple or tuple exceptions:** Catch distinct cases with separate `except` blocks or group related ones in a tuple (`except (ValueError, TypeError):`).

- **`else:`** runs only when the `try` block finishes **without** raising an exceptionâ€”keeping post-success logic separate from code that might fail.

- **`finally:`** always runs on exit from the `try`/`except`/`else` structure, making it ideal for cleanup actions (though `with` context managers handle file and lock cleanup even more cleanly).

```python
def parse_positive_int(raw_value):
    try:
        value = int(raw_value)
    except ValueError as exc:
        raise ValueError(f"Expected an integer, got {raw_value!r}") from exc
    else:
        if value <= 0:
            raise ValueError(f"Expected a positive integer, got {value}")
        return value
    finally:
        pass  # Runs whether or not an exception occurred
```

---
## 3. Debugging

When a script misbehaves or raises a traceback, work systematically instead of guessing:

1. **Read the traceback bottom-up:** The last line names the exception type and message; the lines above show the call stack leading to the failure point.

2. **Reproduce with a minimal input:** Isolate the smallest input or state that triggers the error.

3. **Inspect intermediate state:** Use targeted logging or Python's built-in debugger (`breakpoint()` to drop into `pdb`) to check variable values, types, and loop indices right before the failure.

4. **Verify assumptions:** Check whether empty collections, `None`, whitespace-only strings, or boundary values (`0`, `-1`) enter functions unexpectedly.

```python
def average_scores(scores):
    # breakpoint()  # Uncomment during interactive debugging to inspect 'scores'
    if not scores:
        return 0.0
    return sum(scores) / len(scores)
```

---
## 4. Logging Errors

For scripts and services, use Python's `logging` module rather than `print()` so errors include timestamps, severity levels, and full stack traces:

- Call **`logger.exception("Context message")`** inside an `except` block to log the message along with the active traceback automatically.

- Use **`logger.error("Context message", exc_info=True)`** when logging an error outside a direct `except` handler or when customizing output.

- Include key contextâ€”such as file path, record ID, or operation nameâ€”so you can pinpoint _which_ item failed.

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)
logger = logging.getLogger("etl_job")

def load_count(path):
    try:
        with open(path, "r", encoding="utf-8") as f:
            return int(f.read().strip())
    except (FileNotFoundError, ValueError):
        logger.exception("Failed to load integer count from %s", path)
        return None
```

