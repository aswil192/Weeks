Python collections group multiple values into structured containers. Choosing the right oneâ€”**list**, **tuple**, **set**, or **dictionary**â€”depends on whether you need ordering, mutability, uniqueness, or key-based lookup.

The comparison table diagram below contrasts Lists, Tuples, Sets, and Dictionaries across ordering, indexing, mutability, duplicate allowance, and allowed element types.

![Pasted image 20261212132849.png](extra/Pasted%20image%2020261212132849.png)

slicing diagram shows how positive and negative indices map to sequence elements.

![Pasted image 20261212132903.jpg](extra/Pasted%20image%2020261212132903.jpg)

---
## 1. Lists

A **list** is an ordered, mutable sequence created with square brackets `[]` or `list()`. Elements can be accessed by zero-based or negative index (`-1` is the last item), extracted with slices `[start:stop:step]`, and modified in place.

```python
tasks = ["parse", "validate", "export"]

first = tasks[0]          # "parse"
last = tasks[-1]          # "export"
subset = tasks[0:2]       # ["parse", "validate"]

tasks.append("notify")    # add at end
tasks[1] = "clean"        # update element
popped = tasks.pop()      # remove and return last item ("notify")
```

---
## 2. Tuples

A **tuple** is an ordered, immutable sequence typically written with parentheses `()` or commas (a single-item tuple requires a trailing comma: `(42,)`). Because its contents cannot be reassigned after creation, a tuple safely represents fixed recordsâ€”such as RGB colors or coordinatesâ€”and can serve as a dictionary key if all its elements are hashable.

```python
point = (12.5, -4.0)
x, y = point              # tuple unpacking
single = ("only_one",)    # trailing comma makes it a tuple
```

---
## 3. Sets

A **set** is an unordered collection of unique, hashable elements written with curly braces `{1, 2, 3}` or `set()` (note that `{}` creates an empty dictionary, not an empty set). Sets automatically discard duplicate entries and support mathematical set operations such as union (`|`), intersection (`&`), and difference (`-`).

```python
backend_tags = {"python", "sql", "api"}
frontend_tags = {"api", "css", "python"}

shared = backend_tags & frontend_tags      # {"python", "api"}
backend_only = backend_tags - frontend_tags # {"sql"}
backend_tags.add("docker")                  # duplicates are ignored
```

---
## 4. Dictionaries

A **dictionary** (`dict`) stores `key: value` pairs using `{key: value}` or `dict()`. Keys must be unique and hashable (such as strings, numbers, or tuples of hashables), while values can be any object. Lookups and updates by key run in average constant time, and `.get(key, default)` avoids `KeyError` when a key is missing.

```python
user = {"name": "Asha", "role": "analyst", "active": True}

role = user["role"]                       # "analyst" (raises KeyError if absent)
dept = user.get("department", "general")  # "general" (safe default)
user["active"] = False                    # update existing key
user["level"] = 2                         # insert new key
```

---
## Quick Cheat Table

|**Collection**|**Syntax**|**Ordered?**|**Mutable?**|**Duplicates?**|**Primary Strength**|
|---|---|---|---|---|---|
|**List**|`[1, 2, 3]`|Yes|Yes|Yes|Ordered, changeable sequences|
|**Tuple**|`(1, 2, 3)`|Yes|No|Yes|Fixed records, dict keys, lighter footprint|
|**Set**|`{1, 2, 3}`|No|Yes|No|Fast membership tests and set math|
|**Dictionary**|`{"a": 1}`|Yes (3.7+)|Yes|Keys: No; Values: Yes|Fast lookup by unique key|