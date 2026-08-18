# 01 — Exceptions (try / except / else / finally)

## 📖 Lecture Notes

An **exception** is an error that occurs while a program is running, which — if left unhandled — crashes the program immediately. You've already caused several of these in earlier lessons (a `ValueError` from converting `"hello"` to `int`, a `KeyError` from a missing dictionary key, and so on).

**Exception handling** lets you anticipate errors and respond gracefully instead of letting the whole program crash.

### The basic try/except block
```python
try:
    age = int(input("Enter your age: "))
    print(f"Next year you'll be {age + 1}")
except ValueError:
    print("That's not a valid number.")
```
Python attempts everything inside `try`. If an error of the specified type occurs, it jumps straight to the matching `except` block instead of crashing.

### Catching specific exception types
Always try to catch the *specific* exception you expect, rather than catching everything blindly — this keeps you from accidentally hiding bugs you didn't anticipate.

| Exception | Common cause |
|---|---|
| `ValueError` | Invalid conversion, e.g. `int("abc")` |
| `TypeError` | Wrong type used in an operation, e.g. `"a" + 5` |
| `ZeroDivisionError` | Dividing by zero |
| `KeyError` | Missing dictionary key |
| `IndexError` | List index out of range |
| `FileNotFoundError` | Trying to open a file that doesn't exist |

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero.")
```

### Catching multiple exception types
```python
try:
    value = int(input("Enter a number: "))
    result = 100 / value
except ValueError:
    print("That wasn't a valid number.")
except ZeroDivisionError:
    print("Can't divide by zero.")
```

### `else` and `finally`
- `else` runs only if the `try` block succeeded with **no** exception.
- `finally` always runs, no matter what happened — commonly used for cleanup (like closing a file or a connection).

```python
try:
    number = int(input("Enter a number: "))
except ValueError:
    print("Invalid input.")
else:
    print(f"You entered {number}, nice!")
finally:
    print("Done processing your input.")
```

### Raising your own exceptions
You can deliberately trigger an exception with `raise` — useful for enforcing rules in your own functions.
```python
def withdraw(balance, amount):
    if amount > balance:
        raise ValueError("Insufficient funds")
    return balance - amount
```

## 💻 Examples

### Example 1 — Safe number input
```python
try:
    age = int(input("Enter your age: "))
    print(f"You are {age} years old.")
except ValueError:
    print("Please enter a whole number.")
```
**Sample run (bad input):**
```
Enter your age: banana
Please enter a whole number.
```

### Example 2 — Handling multiple possible errors
```python
data = {"a": 1, "b": 2}

try:
    key = input("Enter a key to look up: ")
    print(data[key])
except KeyError:
    print("That key doesn't exist in the dictionary.")
```
**Sample run:**
```
Enter a key to look up: c
That key doesn't exist in the dictionary.
```

### Example 3 — Using finally for cleanup-style code
```python
try:
    numbers = [1, 2, 3]
    print(numbers[5])
except IndexError:
    print("That index is out of range.")
finally:
    print("Finished checking the list.")
```
**Output:**
```
That index is out of range.
Finished checking the list.
```

## ✏️ Exercises

1. Write a program that asks the user for a number and safely handles the case where they type something that isn't a number, using `try`/`except ValueError`.
2. Write a program that divides `100` by a user-provided number, safely handling both `ValueError` (bad input) and `ZeroDivisionError` (dividing by zero) with separate messages.
3. Write a function `get_item(my_list, index)` that safely returns `my_list[index]`, catching `IndexError` and returning `None` instead of crashing if the index is invalid.
4. Use `raise` inside a function `set_age(age)` that raises a `ValueError` with a custom message if `age` is negative, and otherwise returns the age.
5. **Challenge:** Build a small "safe calculator" that asks the user for two numbers and an operator (`+`, `-`, `*`, `/`), then performs the calculation. Handle `ValueError` for bad number input and `ZeroDivisionError` for division by zero, and use `else` to print the result only when everything succeeded.

---
⬅️ Previous: [Section 5 — Modules & Files](../05-modules-and-files/03-json-and-csv.md) | ➡️ **Section Complete!** Next: [07 — Object-Oriented Programming](../07-oop/01-classes-and-objects.md)
