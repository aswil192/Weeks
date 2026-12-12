Python is a high-level, dynamically typed programming language known for clean indentation and readable syntax. Mastering these five core building blocks gives you everything needed to write clear, working Python programs.

The tree diagram below maps out Python's core data type categoriesâ€”Numeric, Dictionary, Boolean, Set, and Sequence Typeâ€”showing how individual types such as Integer, Float, String, List, and Tuple group together.

![Pasted image 20261212131222.jpg](extra/Pasted%20image%2020261212131222.jpg)

---
## 1. Variables and Data Types

A **variable** is a named label referencing an object stored in memory. Python uses **dynamic typing**, so you do not declare a type upfrontâ€”assigning a value with `=` binds the name to that object, and reassigning can point the name to an object of a different type.

```python
score = 100          # int
price = 19.99        # float
title = "Python 101" # str
is_ready = True      # bool
tags = ["core", "basics"]  # list
```

Use `type(value)` to inspect an object's class at runtime, and `isinstance(value, int)` to check type compatibility safely.

---
## 2. Operators

Operators perform computations, comparisons, and logic on values:

- **Arithmetic:** `+`, `-`, `*`, `/` (true division returning `float`), `//` (floor division), `%` (remainder/modulo), `**` (exponentiation).

- **Comparison:** `==`, `!=`, `<`, `<=`, `>`, `>=` â€” return `True` or `False`, and can be chained (`0 < x < 10`).

- **Logical:** `and`, `or`, `not` â€” use short-circuit evaluation, returning an operand or boolean as needed.

- **Assignment & Compound:** `=`, `+=`, `-=`, `*=`, `/=`, `//=`, `%=` update a variable in place (for immutable types like `int` or `str`, rebinding a new object).

- **Membership & Identity:** `in` and `not in` test containment in sequences/collections; `is` and `is not` test whether two references point to the exact same object in memory (use `==` for value equality).

```python
total = 10 + 5 * 2   # 20 (multiplication before addition)
halves = 7 / 2       # 3.5
whole = 7 // 2       # 3
remainder = 7 % 2    # 1
in_range = 1 <= whole < 5  # True
```

---
## 3. Input and Output

- **`input(prompt)`** pauses execution, optionally prints `prompt`, waits for the user to press Enter, and **always returns a `str`**.

- **`print(*objects, sep=" ", end="\n")`** writes values to standard output, separating items with `sep` and ending with `end`.

- **f-strings** (`f"..."`) embed expressions directly inside braces `{}` for clean, readable formatting.

```python
name = input("Enter your name: ")
items = int(input("How many items? "))
unit_price = 4.50

print(f"{name}: total is ${items * unit_price:.2f}")
```

---
## 4. Type Conversion

Because `input()` returns text, numeric calculations require explicit conversionâ€”called **type casting**â€”using constructor functions:

- `int("25")` converts numeric text to `25`; `int(3.9)` truncates toward zero to `3`.

- `float("3.14")` converts text or integers to floating-point (`3.0`).

- `str(42)` converts numbers or other values to strings (`"42"`).

- `bool(x)` evaluates falsy values (`0`, `0.0`, `""`, `[]`, `{}`, `None`) to `False` and most other values to `True`.

```python
raw_age = "29"
age = int(raw_age)
next_year = age + 1
summary = "Turning " + str(next_year) + " next year"
```

Non-numeric strings such as `int("abc")` raise a `ValueError`, so wrap untrusted user input in `try ... except ValueError:` when needed.

---
## 5. Python Coding Practices

- **Indentation:** Use **4 spaces** per indentation level; never mix tabs and spaces.

- **Comments & Docstrings:** Explain _why_ non-obvious decisions exist with `#` comments, and document modules, functions, and classes with triple-quoted `"""..."""` docstrings.

