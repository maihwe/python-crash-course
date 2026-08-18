# 02 — Comparison & Logical Operators

## 📖 Lecture Notes

Conditionals rely on expressions that evaluate to `True` or `False`. These come from two families of operators: **comparison operators** and **logical operators**.

### Comparison operators
These compare two values and always produce a `bool`.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `==` | Equal to | `5 == 5` | `True` |
| `!=` | Not equal to | `5 != 3` | `True` |
| `>` | Greater than | `5 > 3` | `True` |
| `<` | Less than | `5 < 3` | `False` |
| `>=` | Greater than or equal | `5 >= 5` | `True` |
| `<=` | Less than or equal | `4 <= 5` | `True` |

⚠️ **Common beginner mistake:** `=` assigns a value; `==` compares two values. Mixing them up is one of the most frequent early bugs.
```python
x = 5     # assignment
x == 5    # comparison -> True
```

### Logical operators
These combine multiple `True`/`False` expressions.

| Operator | Meaning | Example |
|---|---|---|
| `and` | True only if **both** sides are true | `age > 18 and has_id` |
| `or` | True if **at least one** side is true | `is_admin or is_owner` |
| `not` | Flips True to False and vice versa | `not is_active` |

```python
age = 25
has_ticket = True

if age >= 18 and has_ticket:
    print("Entry allowed")
```

### Short-circuit evaluation
Python stops evaluating `and`/`or` chains as soon as the result is already determined:
- In `A and B`, if `A` is `False`, Python never even checks `B` — the result is already `False`.
- In `A or B`, if `A` is `True`, Python never checks `B` — the result is already `True`.

This isn't just a performance detail — it's often used intentionally, e.g. checking that a variable exists before checking a property on it.

## 💻 Examples

### Example 1 — Comparison operators in action
```python
a = 10
b = 20

print(a == b)   # False
print(a != b)   # True
print(a < b)    # True
print(a >= 10)  # True
```

### Example 2 — Combining conditions with and / or
```python
age = 17
has_parent_consent = True

if age >= 18 or has_parent_consent:
    print("Can participate")
else:
    print("Cannot participate")
```
**Output:**
```
Can participate
```

### Example 3 — Using `not`
```python
is_raining = False

if not is_raining:
    print("Great day for a walk")
```
**Output:**
```
Great day for a walk
```

## ✏️ Exercises

1. Given `x = 15`, write and print the result of all six comparison operators between `x` and `10`.
2. Write a program that checks whether a person can vote: they must be `age >= 18` **and** `is_citizen == True`. Print the correct message either way.
3. Write a program that grants a discount if `is_member` is `True` **or** `total_spent > 100`. Test it with different combinations of both variables.
4. Using `not`, write a program that prints `"Available"` if a `is_booked` variable is `False`, and `"Unavailable"` otherwise — without writing an `else` block (hint: you only need one `if` and `not`).
5. **Challenge:** Write a single condition (no nested `if`s) that checks whether a number `n` is between `1` and `100` **inclusive**, using `and`. Then rewrite the same check using Python's chained comparison shortcut: `1 <= n <= 100`. Confirm both give the same result.

---
⬅️ Previous: [01 — Conditionals](01-conditionals.md) | ➡️ Next: [03 — for Loops](03-for-loops.md)
