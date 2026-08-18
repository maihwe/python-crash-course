# 10 — Type Conversion

## 📖 Lecture Notes

**Type conversion** (also called **type casting**) means changing a value from one type to another — for example, turning the string `"25"` into the integer `25` so you can do math with it.

You already saw a preview of this in Lesson 5 with `input()`, which always returns a string.

### The conversion functions

| Function | Converts to | Example |
|---|---|---|
| `int(x)` | Integer | `int("25")` → `25` |
| `float(x)` | Float | `float("3.14")` → `3.14` |
| `str(x)` | String | `str(25)` → `"25"` |
| `bool(x)` | Boolean | `bool(0)` → `False` |

### Rules and gotchas

**1. Not everything can convert.** `int("hello")` will crash with a `ValueError`, because `"hello"` isn't a number. Always be sure the value actually represents what you're converting it to.

**2. `int()` truncates floats — it doesn't round.**
```python
int(9.9)   # 9, not 10 — it just chops off the decimal
```

**3. Converting to `bool` follows "truthy/falsy" rules.** These values convert to `False`:
- `0`, `0.0`
- `""` (empty string)
- `[]`, `{}`, `()` (empty collections — covered in Section 3)
- `None`

Everything else converts to `True`.
```python
bool(0)        # False
bool(1)        # True
bool("")       # False
bool("hi")     # True
bool("False")  # True!  <- a non-empty string is always truthy, even this one
```
That last line trips up a lot of beginners — `"False"` is a non-empty string, so Python considers it truthy. Never rely on converting a string like `"False"` to check a boolean condition directly.

**4. You can't directly add a string and a number.**
```python
"Age: " + 25          # ❌ TypeError
"Age: " + str(25)     # ✅ "Age: 25"
```

## 💻 Examples

### Example 1 — Converting input for math
```python
age_input = input("Enter your age: ")   # this is a string
age = int(age_input)                     # now it's a number
print(age + 1)
```
**Sample run:**
```
Enter your age: 25
26
```

### Example 2 — Building a message with str()
```python
score = 95
message = "Your score is: " + str(score) + "%"
print(message)
```
**Output:**
```
Your score is: 95%
```
(Note: an f-string like `f"Your score is: {score}%"` avoids needing `str()` at all — this example shows you the manual way so you understand what's happening underneath.)

### Example 3 — Truthy/falsy in practice
```python
values = [0, 1, "", "hello", [], [1, 2], None]

for v in values:
    print(v, "->", bool(v))
```
**Output:**
```
0 -> False
1 -> True
 -> False
hello -> True
[] -> False
[1, 2] -> True
None -> False
```
(You haven't formally learned `for` loops yet — that's Lesson 3 in Section 2 — but you can read this one intuitively: it just checks each value's truthiness one by one.)

## ✏️ Exercises

1. Convert the string `"100"` to an integer and add `50` to it. Print the result.
2. Convert the float `9.75` to an integer. What happens to the `.75`? Print the result and explain in a comment.
3. Ask the user for two numbers using `input()`, convert both to `float`, and print their product.
4. Predict, then test: is `bool("0")` `True` or `False`? Is it different from `bool(0)`? Explain the difference in a comment.
5. **Challenge:** Write a small "age calculator" — ask for the user's birth year as input, convert it properly, and print their age in the current year (`2026`). Handle the case where they type something that isn't a number by wrapping the conversion in a `try`/`except` block (a sneak peek — we'll cover this properly in Section 6, but try Googling "python try except" to get a head start).

---
⬅️ Previous: [09 — Comments & Style](09-comments-and-style.md) | ➡️ **Section Complete!** Next: [02 — Control Flow](../02-control-flow/01-conditionals.md)
