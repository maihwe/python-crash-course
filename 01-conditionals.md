# 01 — Conditionals (if / elif / else)

## 📖 Lecture Notes

So far, every program you've written runs every line, in order, every time. **Conditionals** let your program make decisions — run certain code *only if* something is true.

### The `if` statement
```python
age = 20

if age >= 18:
    print("You are an adult")
```
Notice two important things:
1. The line ends in a colon `:`.
2. The code that should run *if* the condition is true is **indented** (4 spaces, by convention). Indentation isn't just style in Python — it's how Python knows what belongs inside the `if` block.

### `if` / `else`
```python
if age >= 18:
    print("You are an adult")
else:
    print("You are a minor")
```

### `if` / `elif` / `else`
Use `elif` ("else if") to check multiple conditions in sequence. Python checks them top to bottom and runs the **first** one that's true, then skips the rest.
```python
score = 75

if score >= 90:
    print("Grade: A")
elif score >= 70:
    print("Grade: B")
elif score >= 50:
    print("Grade: C")
else:
    print("Grade: F")
```

### Nesting conditionals
An `if` can contain another `if` inside it. Useful, but don't overdo it — deeply nested conditionals get hard to read.
```python
if age >= 18:
    if has_id:
        print("Entry allowed")
    else:
        print("ID required")
```

## 💻 Examples

### Example 1 — Simple if/else
```python
temperature = 15

if temperature > 30:
    print("It's hot")
else:
    print("It's not that hot")
```
**Output:**
```
It's not that hot
```

### Example 2 — Grading system with elif chain
```python
score = 82

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
elif score >= 60:
    grade = "D"
else:
    grade = "F"

print(f"Score: {score} -> Grade: {grade}")
```
**Output:**
```
Score: 82 -> Grade: B
```

### Example 3 — Nested conditionals
```python
is_member = True
cart_total = 120

if is_member:
    if cart_total > 100:
        print("You get free shipping and a 10% discount!")
    else:
        print("You get free shipping.")
else:
    print("Join our membership to unlock perks.")
```
**Output:**
```
You get free shipping and a 10% discount!
```

## ✏️ Exercises

1. Write a program that checks if a number is positive, negative, or zero, and prints the correct message for each case.
2. Write a simple login checker: if `username == "admin"` and `password == "1234"`, print `"Access granted"`. Otherwise, print `"Access denied"`.
3. Write a program that takes a person's age and prints `"Child"` (0–12), `"Teenager"` (13–19), or `"Adult"` (20+), using an `if`/`elif`/`else` chain.
4. Write a nested conditional: check if a number is even or odd, AND whether it's positive or negative — print all four possible combined outcomes correctly (e.g. `"Positive and even"`).
5. **Challenge:** Build a simple BMI category checker. Given `weight` (kg) and `height` (m), calculate `bmi = weight / (height ** 2)`, then print `"Underweight"` (below 18.5), `"Normal"` (18.5–24.9), `"Overweight"` (25–29.9), or `"Obese"` (30+).

---
⬅️ Previous: [Section 1 — Foundations](../01-foundations/10-type-conversion.md) | ➡️ Next: [02 — Comparison & Logical Operators](02-comparison-logical-operators.md)
