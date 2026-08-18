# 06 — Strings

## 📖 Lecture Notes

A **string** is text — any sequence of characters wrapped in quotes. Python treats `'single quotes'` and `"double quotes"` identically; pick one style and stay consistent (double quotes are the more common convention).

```python
name = "Mathias"
message = 'Hello there'
```

Use **triple quotes** (`'''...'''` or `"""..."""`) for strings that span multiple lines:
```python
bio = """Mathias is a Go developer
who is now learning Python."""
```

### Strings are sequences
A string is a sequence of individual characters, and each character has a position called an **index**, starting at `0`.

```python
word = "Python"
#        P  y  t  h  o  n
#        0  1  2  3  4  5
```

You can access a single character with square brackets:
```python
print(word[0])    # 'P'
print(word[-1])   # 'n'  (negative index counts from the end)
```

### Slicing
You can grab a *range* of characters using `[start:end]` — this is called **slicing**. The `start` is included, the `end` is excluded.

```python
print(word[0:3])   # 'Pyt'
print(word[2:])    # 'thon' (from index 2 to the end)
print(word[:4])    # 'Pyth' (from the start to index 4)
```

### Concatenation and repetition
```python
greeting = "Hello, " + "Mathias"   # concatenation (joining)
line = "-" * 10                     # repetition
```

### Strings are immutable
Once created, a string cannot be changed in place. Any "modification" actually creates a brand-new string.
```python
word = "cat"
word[0] = "b"   # ❌ This will raise an error — strings can't be edited this way
```

## 💻 Examples

### Example 1 — Indexing and slicing
```python
language = "Python"
print(language[0])     # first character
print(language[-1])    # last character
print(language[0:3])   # first 3 characters
print(language[3:])    # everything from index 3 onward
```
**Output:**
```
P
n
Pyt
hon
```

### Example 2 — Concatenation with f-strings (the modern, preferred way)
```python
first = "Mathias"
role = "developer"

# f-strings let you embed variables directly inside a string
intro = f"My name is {first} and I am a {role}."
print(intro)
```
**Output:**
```
My name is Mathias and I am a developer.
```
f-strings (the `f` before the quote) are the cleanest way to build strings with variables in modern Python — you'll use this constantly.

### Example 3 — Multi-line strings
```python
message = """Dear learner,
Welcome to Python.
Keep going — you're doing great.
"""
print(message)
```
**Output:**
```
Dear learner,
Welcome to Python.
Keep going — you're doing great.

```

## ✏️ Exercises

1. Store your full name in a variable and print just the first 3 letters using slicing.
2. Given `word = "programming"`, print the last 4 letters using negative-index slicing.
3. Using an f-string, create a sentence that includes a `name` variable and an `age` variable, e.g. `"Mathias is 25 years old."`
4. Given `sentence = "Python is powerful"`, use slicing to print only the word `"powerful"` (figure out the correct start index by counting characters).
5. **Challenge:** Without using the built-in `len()` function, write a comment explaining how you'd guess the length of a string just by looking at its slice output. Then look up `len()` and use it to check your guess on a string of your choice.

---
⬅️ Previous: [05 — Input & Output](05-input-and-output.md) | ➡️ Next: [07 — String Methods & Formatting](07-string-methods-formatting.md)
