
Program flow determines the order in which Python executes statements—moving beyond top-to-bottom execution to branch on conditions, repeat tasks, jump out of loops, and solve multi-step problems cleanly.

---
## 1. Conditional Statements

Conditional statements choose which code block runs based on whether a boolean expression (or truthy/falsy value) evaluates to `True` or `False`:

- `if`: Executes a block only when the condition is `True`.

- `elif` (else-if): Checks additional conditions in order when earlier conditions are `False`; you can chain any number of `elif` clauses.

- `else`: Runs a fallback block when every preceding `if` and `elif` condition is `False`.

```python
score = 84

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "D"
```

Python evaluates `if / elif / else` from top to bottom and stops at the **first** matching branch, so order matters when testing overlapping ranges.

---
## 2. Loops

oops repeat a block of code without duplicating logic:

- **`for` loops:** Iterate over each item in a sequence or iterable (`list`, `str`, `range`, `dict`). Best when you know the collection or count upfront.

- **`while` loops:** Repeat as long as a condition remains `True`. Best when termination depends on state or user input—always update state inside the loop to avoid an infinite loop.

```python
# for loop over a range
for attempt in range(1, 4):
    print(f"Attempt {attempt}")

# while loop until a condition changes
remaining = 3
while remaining > 0:
    print(f"Remaining: {remaining}")
    remaining -= 1
```

---
## 3. Nested Conditions

**Nested conditions** place an `if`/`elif`/`else` block (or a loop) inside another conditional branch or loop. Use them when a second decision only makes sense after a prerequisite check passes.

```python
has_ticket = True
age = 15

if has_ticket:
    if age >= 18:
        print("Admitted to evening screening")
    else:
        print("Admitted to matinee only")
else:
    print("Please purchase a ticket first")
```

Deep nesting quickly becomes hard to read. You can often flatten nested `if` blocks using `and` conditions or **guard clauses** (`if not has_ticket: ...`) that exit early.

---
## 4. Control Statements

Control statements alter normal loop execution from inside a `for` or `while` body:

|**Statement**|**Behavior**|**Typical Use**|
|---|---|---|
|`break`|Immediately exits the nearest enclosing loop|Stop once a target item or error condition is found|
|`continue`|Skips the rest of the current iteration and moves to the next loop check|Bypass invalid rows, blanks, or filtered items|
|`pass`|Does nothing (a syntactic placeholder)|Stub out an unimplemented branch or loop body temporarily|
```python
numbers = [4, -1, 7, 0, 9]

for n in numbers:
    if n < 0:
        continue   # skip negative numbers
    if n == 0:
        break      # stop at zero sentinel
    print(n * 2)
```

