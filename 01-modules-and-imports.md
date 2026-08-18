# 01 — Modules & Imports

## 📖 Lecture Notes

A **module** is just a Python file full of reusable code — functions, variables, classes — that you can bring into another file using `import`. Python comes with a huge collection of built-in modules (the **standard library**), and you can also write your own.

### Importing a built-in module
```python
import math

print(math.sqrt(16))     # 4.0
print(math.pi)             # 3.141592653589793
```

### Importing specific items from a module
If you only need one or two things from a module, you can import them directly, so you don't need the `module.` prefix each time:
```python
from math import sqrt, pi

print(sqrt(16))   # 4.0
print(pi)           # 3.141592653589793
```

### Renaming on import (aliasing)
Common for modules with long names, or by strong convention (like `pandas as pd` in data science):
```python
import math as m
print(m.sqrt(25))   # 5.0
```

### A few essential standard library modules

| Module | What it's for |
|---|---|
| `math` | Mathematical functions (`sqrt`, `pi`, `floor`, `ceil`) |
| `random` | Random number generation and choices |
| `datetime` | Working with dates and times (Section 8 covers this in depth) |
| `os` | Interacting with the operating system (files, paths, environment) |
| `json` | Reading/writing JSON data (Lesson 3 of this section) |

### Your own modules
Any `.py` file you write can be imported into another. If you have `helpers.py` with a function `greet()` inside it, another file in the same folder can do:
```python
import helpers
helpers.greet()
```

## 💻 Examples

### Example 1 — Using the math module
```python
import math

radius = 5
area = math.pi * radius ** 2
print(f"Circle area: {area:.2f}")
print(f"Square root of 81: {math.sqrt(81)}")
```
**Output:**
```
Circle area: 78.54
Square root of 81: 9.0
```

### Example 2 — Using the random module
```python
import random

dice_roll = random.randint(1, 6)
print(f"You rolled a {dice_roll}")

fruits = ["apple", "banana", "cherry"]
print(f"Random pick: {random.choice(fruits)}")
```
**Sample output (varies each run):**
```
You rolled a 4
Random pick: banana
```

### Example 3 — Importing specific functions
```python
from random import randint, shuffle

numbers = [1, 2, 3, 4, 5]
shuffle(numbers)   # shuffles the list in place
print(numbers)

print(randint(10, 20))
```
**Sample output (varies each run):**
```
[3, 1, 5, 2, 4]
17
```

## ✏️ Exercises

1. Use the `math` module to calculate the square root of `144` and the value of `math.pi` rounded to 2 decimal places.
2. Use `random.randint()` to simulate rolling two six-sided dice and print their sum.
3. Use `random.choice()` on a list of at least 5 options to build a simple "decision maker" that picks one randomly each time you run the script.
4. Import only `sqrt` and `pow` from the `math` module (not the whole module), and use both in a small calculation.
5. **Challenge:** Use `random.shuffle()` to shuffle a list of 6 playing cards (represented as strings, e.g. `"Ace"`, `"King"`, etc.), then use slicing to "deal" the first 2 cards to a player, printing what they received.

---
⬅️ Previous: [Section 4 — Functions](../04-functions/04-recursion.md) | ➡️ Next: [02 — File Handling](02-file-handling.md)
