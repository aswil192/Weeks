Functions package a named block of reusable logic so you can call it whenever needed instead of copying and pasting code. They take inputs (parameters), perform work inside their own scope, and optionally send back a result (return value).

![Pasted image 20261212133652.jpg](extra/Pasted%20image%2020261212133652.jpg)

---
## 1. Function Creation

Define a function using the `def` keyword, a descriptive `snake_case` name, parentheses `()`, a colon `:`, and an indented body. Calling a function requires parentheses `()` after its nameâ€”referencing `greet` without `()` refers to the function object itself rather than running it.

```python
def greet(name):
    """Return a friendly greeting for the given name."""
    message = f"Hello, {name}!"
    return message

print(greet("Maya"))  # "Hello, Maya!"
```

---
## 2. Parameters

**Parameters** are the variables listed in a function's definition; **arguments** are the concrete values supplied when calling it. Python supports several parameter styles to make calls clear and flexible:

- **Positional arguments:** Matched by order (`subtract(10, 3)` sets `a = 10`, `b = 3`).

- **Keyword arguments:** Matched by parameter name (`subtract(b=3, a=10)`), improving readability regardless of order.

```python
def format_price(amount, currency="INR", tax_rate=0.0):
    final_amount = amount * (1 + tax_rate)
    return f"{currency} {final_amount:.2f}"

print(format_price(500))                          # "INR 500.00"
print(format_price(500, tax_rate=0.18))            # "INR 590.00"
```

---
## 3. Return Values

The `return` statement exits a function immediately and passes a value back to the caller. A function without a `return` statementâ€”or with an empty `return`â€”returns `None`.

- **Single value:** `return total` hands back one computed result.

- **Multiple values:** `return min_val, max_val` packs values into a `tuple`, which callers can unpack cleanly (`low, high = bounds(nums)`).

- **Early return:** Returning early on invalid or edge-case inputs keeps the main logic unindented and easier to read.

```python
def min_max(values):
    if not values:
        return None, None
    return min(values), max(values)

lowest, highest = min_max([12, 4, 29, 8])  # lowest = 4, highest = 29
```

---
## 4. Scope

**Scope** determines where a variable name is visible and can be accessed. Python resolves names using the **LEGB** lookup order from innermost to outermost:

|**Layer**|**Meaning**|**Where It Lives**|
|---|---|---|
|**L**|**Local**|Inside the current function (including its parameters)|
|**E**|**Enclosing**|Inside outer function(s) wrapping a nested function|
|**G**|**Global**|At the top level of the current module/script|
|**B**|**Built-in**|Predefined Python names such as `len`, `range`, and `Exception`|
Variables created inside a function are local to that call and disappear when the function returns. Reading a global variable works directly, but **assigning** to that name inside a function creates a local variable unless declared `global` (or `nonlocal` for an enclosing function). Passing inputs as parameters and returning outputs is generally safer than mutating global state.

```python
multiplier = 2

def scale(x):
    # Reads global 'multiplier' without modifying global state
    return x * multiplier

print(scale(6))  # 12
```

---
## 5. Reusable Code

Well-crafted functions turn repeated operations into reliable building blocks:

- **Single responsibility:** Give each function one clear job (for example, `parse_rows`, `validate_record`, `format_report`) rather than cramming parsing, math, and printing into one block.

- **Avoid side-effect surprises:** Prefer pure functions that depend on their parameters and return values instead of silently reading or mutating external variables.

- **Document intent:** Write a concise docstring explaining what the function expects, returns, and any edge cases, and keep functions short enough to read in one glance.




