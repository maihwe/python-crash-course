# 09 — Comments & Style

## 📖 Lecture Notes

A **comment** is a note left in your code for humans to read — Python completely ignores it when running the program. Comments exist to explain *why* code does something, not just *what* it does (the code itself already shows the "what").

### Single-line comments
Start with `#`. Everything after it, on that line, is ignored by Python.
```python
# This calculates the total price after tax
total = price * 1.075
```

### Multi-line comments
Python has no true "multi-line comment" syntax — the convention is either multiple `#` lines, or a triple-quoted string (technically a string, but commonly used this way when it isn't assigned to anything):
```python
# This section handles user login.
# It checks the password against the stored hash
# and returns True or False.

"""
This is also sometimes used as a
multi-line comment block, though it's
technically an unused string.
"""
```

### When to comment (and when not to)
- ✅ Comment *why* you made a decision, especially anything non-obvious.
- ✅ Comment to briefly label a chunk of code for a reader skimming quickly.
- ❌ Don't comment the obvious: `x = 5  # set x to 5` adds nothing.
- ❌ Don't leave old, commented-out code lying around — delete it (your version control, like Git, already remembers it).

### Naming things well matters more than comments
The best comment is often the one you didn't need to write, because your variable and function names already made the code self-explanatory.
```python
# Less clear:
d = 5   # number of days

# Clearer — no comment needed:
number_of_days = 5
```

### PEP 8 — Python's style guide
Python has an official style guide called **PEP 8**. A few habits worth building from day one:
- Use `snake_case` for variables and functions.
- Use 4 spaces for indentation (not tabs, not 2 spaces).
- Keep lines under ~79–99 characters where reasonable.
- Add a blank line between logical sections of code.
- Use meaningful names, not single letters (except in short, obvious contexts like loop counters).

## 💻 Examples

### Example 1 — Good vs. unnecessary comments
```python
# Unnecessary — the code already says this
age = 25  # set age to 25

# Useful — explains a non-obvious business rule
age = 25  # minimum age for account eligibility, per company policy
```

### Example 2 — Using comments to organize a script
```python
# --- User details ---
name = "Mathias"
age = 25

# --- Calculations ---
birth_year = 2026 - age

# --- Output ---
print(f"{name} was likely born around {birth_year}")
```
**Output:**
```
Mathias was likely born around 2001
```

### Example 3 — Well-named variables reduce the need for comments
```python
# Before: unclear without a comment
d = 30
p = 4.99
t = d * p  # total cost

# After: self-explanatory, no comment needed
days_subscribed = 30
price_per_day = 4.99
total_cost = days_subscribed * price_per_day
```

## ✏️ Exercises

1. Take any script you've written in a previous lesson and add one meaningful comment explaining its overall purpose at the top.
2. Rewrite this poorly-named code using clear `snake_case` variable names, with no comments needed to understand it:
   ```python
   x = 10
   y = 2.5
   z = x * y
   print(z)
   ```
3. Write a short script with section comments (`# --- Section Name ---`) dividing it into "Input," "Processing," and "Output" parts.
4. **Challenge:** Find (or write) a snippet of code with 3 comments that only restate the obvious. Rewrite it so the variable names make all 3 comments unnecessary, then delete them.

---
⬅️ Previous: [08 — Numbers & Operators](08-numbers-and-operators.md) | ➡️ Next: [10 — Type Conversion](10-type-conversion.md)
