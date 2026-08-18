# 02 — Variables

## 📖 Lecture Notes

A **variable** is a name that points to a value stored in memory. Think of it like a labeled box: you put something inside, and from then on, you refer to it by the label instead of the actual contents.

```python
age = 25
```

Here, `age` is the label, `=` is the **assignment operator** (it means "store this value," not "equals" like in math), and `25` is the value being stored.

### Rules for naming variables
- Must start with a letter or underscore (`_`), not a number.
- Can contain letters, numbers, and underscores — no spaces, no hyphens.
- Case-sensitive: `age`, `Age`, and `AGE` are three different variables.
- Cannot be a Python reserved word (like `print`, `if`, `for`, `class`).

### Naming convention
Python style (called **PEP 8**) recommends `snake_case` for variable names: lowercase words separated by underscores. Example: `first_name`, `total_score`, `is_active`.

Good variable names describe *what the value represents*, not just what type it is. `age = 25` is clearer than `x = 25`.

### Reassigning variables
Variables can change value at any time — that's the whole point of calling them "variable" and not "constant."

```python
score = 10
score = 20   # score is now 20, the old value is gone
```

## 💻 Examples

### Example 1 — Storing and using values
```python
name = "Mathias"
age = 25
is_developer = True

print(name)
print(age)
print(is_developer)
```
**Output:**
```
Mathias
25
True
```

### Example 2 — Reassignment
```python
balance = 1000
print(balance)

balance = balance - 200   # spend 200
print(balance)
```
**Output:**
```
1000
800
```
Notice how `balance - 200` was calculated using the *current* value of `balance` before storing the new one.

### Example 3 — Multiple assignment
```python
x, y, z = 1, 2, 3
print(x, y, z)

# Same value to multiple variables
a = b = c = 0
print(a, b, c)
```
**Output:**
```
1 2 3
0 0 0
```

## ✏️ Exercises

1. Create a variable called `city` and store your city's name in it. Print it.
2. Create three variables: `first_name`, `last_name`, and `full_age`. Print each one on its own line.
3. Create a variable `price = 500`. Then create a second variable `discount = 50` and a third variable `final_price` that equals `price - discount`. Print `final_price`.
4. What happens if you try to name a variable `2cool`? Try it, read the error message carefully, and explain in your own words (as a comment in your code) why Python rejects it.
5. **Challenge:** Using multiple assignment in a single line, create three variables `a`, `b`, `c` holding `10`, `20`, `30`. Then swap the values of `a` and `c` in a single line of code (hint: `a, c = c, a`) and print all three to confirm the swap worked.

---
⬅️ Previous: [01 — Hello World](01-hello-world.md) | ➡️ Next: [03 — Data Types](03-data-types.md)
