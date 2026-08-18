# 08 — Numbers & Operators

## 📖 Lecture Notes

Python gives you two main number types for arithmetic: `int` (whole numbers) and `float` (decimals). It supports all the operators you'd expect from math class, plus a few Python-specific ones.

### Arithmetic operators

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | Addition | `5 + 2` | `7` |
| `-` | Subtraction | `5 - 2` | `3` |
| `*` | Multiplication | `5 * 2` | `10` |
| `/` | Division (always returns a float) | `5 / 2` | `2.5` |
| `//` | Floor division (rounds down, drops remainder) | `5 // 2` | `2` |
| `%` | Modulo (remainder after division) | `5 % 2` | `1` |
| `**` | Exponent (power) | `5 ** 2` | `25` |

### Order of operations
Python follows standard math precedence (PEMDAS): parentheses first, then exponents, then multiplication/division, then addition/subtraction.
```python
result = 2 + 3 * 4     # 14, not 20 — multiplication happens first
result = (2 + 3) * 4   # 20 — parentheses force it first
```

### Augmented assignment (shortcuts)
Python offers shorthand for "update this variable based on itself":
```python
score = 10
score += 5    # same as: score = score + 5   -> 15
score -= 2    # same as: score = score - 2   -> 13
score *= 2    # same as: score = score * 2   -> 26
```

### The modulo operator, explained
`%` is one of the most useful operators for beginners to understand deeply. It gives you the **remainder** of a division — which makes it perfect for checking things like "is this number even?"
```python
10 % 2   # 0  -> 10 is evenly divisible by 2 (even)
7 % 2    # 1  -> 7 has a remainder when divided by 2 (odd)
```

## 💻 Examples

### Example 1 — All the arithmetic operators together
```python
a = 17
b = 5

print(a + b)    # 22
print(a - b)    # 12
print(a * b)    # 85
print(a / b)    # 3.4
print(a // b)   # 3
print(a % b)    # 2
print(a ** 2)   # 289
```

### Example 2 — Checking even or odd using modulo
```python
number = 7

if number % 2 == 0:
    print(f"{number} is even")
else:
    print(f"{number} is odd")
```
**Output:**
```
7 is odd
```
(You haven't formally learned `if`/`else` yet — that's next in Section 2 — but this preview shows you exactly why `%` matters.)

### Example 3 — Augmented assignment in a running total
```python
total = 0
total += 100   # deposit
total += 50    # deposit
total -= 30    # withdrawal
print(total)
```
**Output:**
```
120
```

## ✏️ Exercises

1. Given two numbers `a = 23` and `b = 4`, print the results of all seven arithmetic operators (`+ - * / // % **`) applied to them, each labeled clearly.
2. Write code that calculates the area of a rectangle given `length = 12` and `width = 5`, and prints `"Area: <value>"`.
3. Using `%`, write code that checks whether the number `144` is divisible by `12` (hint: the remainder should be `0`).
4. Start with `savings = 500`. Using augmented assignment operators only, simulate: earning `200`, spending `75`, and doubling your remaining savings. Print the final result after each step.
5. **Challenge:** A pizza has 8 slices. Given `people = 3`, calculate how many whole slices each person gets (`//`) and how many slices are left over (`%`). Print both results in a full sentence.

---
⬅️ Previous: [07 — String Methods](07-string-methods-formatting.md) | ➡️ Next: [09 — Comments & Style](09-comments-and-style.md)
