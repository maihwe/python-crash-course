# 03 — Data Types

## 📖 Lecture Notes

Every value in Python has a **type** — it tells Python (and you) what kind of data it's dealing with, which determines what you can do with it.

The core built-in types you'll use constantly:

| Type | Name | Example |
|---|---|---|
| `int` | Integer (whole number) | `25`, `-3`, `0` |
| `float` | Floating-point (decimal) | `3.14`, `-0.5`, `2.0` |
| `str` | String (text) | `"hello"`, `'Mathias'` |
| `bool` | Boolean (true/false) | `True`, `False` |
| `NoneType` | Represents "nothing" | `None` |

Python is **dynamically typed** — you never have to declare a variable's type up front. Python figures it out from the value you assign, and the type can change if you reassign the variable to a different kind of value.

You can check any value's type using the built-in `type()` function.

## 💻 Examples

### Example 1 — Checking types
```python
age = 25
price = 19.99
name = "Mathias"
is_active = True
nothing = None

print(type(age))
print(type(price))
print(type(name))
print(type(is_active))
print(type(nothing))
```
**Output:**
```
<class 'int'>
<class 'float'>
<class 'str'>
<class 'bool'>
<class 'NoneType'>
```

### Example 2 — Type can change on reassignment
```python
value = 10          # int
print(type(value))

value = "ten"        # now a string
print(type(value))
```
**Output:**
```
<class 'int'>
<class 'str'>
```
This is legal in Python, but generally a bad habit — it makes code confusing. Keep a variable's type consistent unless you have a good reason not to.

### Example 3 — Booleans are secretly numbers
```python
print(True + True)    # True behaves like 1
print(False + 5)      # False behaves like 0
```
**Output:**
```
2
5
```
This is a fun (and occasionally useful) quirk: `bool` is technically a subtype of `int` in Python.

## ✏️ Exercises

1. Create one variable of each type: `int`, `float`, `str`, `bool`. Print each one's value and its type using `type()`.
2. Predict the output (without running it) of `type(10 / 2)` — is it `int` or `float`? Then run it and check your answer.
3. Create a variable `mystery = "42"`. Is `mystery` an `int` or a `str`? Print `type(mystery)` to confirm, and explain why in a comment.
4. **Challenge:** Write code that takes `x = 7` and `y = 2.0`, and prints the type of `x + y`. What do you notice about mixing an `int` and a `float`?

---
⬅️ Previous: [02 — Variables](02-variables.md) | ➡️ Next: [04 — The print() Function](04-print-function.md)
