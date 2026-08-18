# 07 — String Methods & Formatting

## 📖 Lecture Notes

A **method** is a function that belongs to a value, called using dot notation: `value.method()`. Strings come with dozens of built-in methods for common tasks like changing case, searching, cleaning, and splitting text.

### Common string methods

| Method | What it does | Example |
|---|---|---|
| `.upper()` | Converts to uppercase | `"hi".upper()` → `"HI"` |
| `.lower()` | Converts to lowercase | `"HI".lower()` → `"hi"` |
| `.title()` | Capitalizes each word | `"john doe".title()` → `"John Doe"` |
| `.strip()` | Removes leading/trailing whitespace | `"  hi  ".strip()` → `"hi"` |
| `.replace(a, b)` | Replaces all `a` with `b` | `"cat".replace("c","b")` → `"bat"` |
| `.split(sep)` | Splits into a list of pieces | `"a,b,c".split(",")` → `["a","b","c"]` |
| `.join(list)` | Joins a list into one string | `"-".join(["a","b"])` → `"a-b"` |
| `.find(x)` | Returns index of first match, or -1 | `"hello".find("l")` → `2` |
| `.startswith(x)` | Checks if string begins with `x` | `"hello".startswith("he")` → `True` |
| `.endswith(x)` | Checks if string ends with `x` | `"hello".endswith("lo")` → `True` |
| `.count(x)` | Counts occurrences of `x` | `"banana".count("a")` → `3` |

Methods **do not change the original string** (remember: strings are immutable) — they return a *new* string. You must store or print the result.

```python
name = "mathias"
name.upper()          # this does nothing useful on its own — the result is thrown away
print(name)            # still "mathias"

name = name.upper()   # now it's saved
print(name)            # "MATHIAS"
```

### f-strings, revisited: formatting numbers
f-strings can also format how numbers display:
```python
price = 3.14159
print(f"Price: {price:.2f}")   # rounds to 2 decimal places → "Price: 3.14"
```

## 💻 Examples

### Example 1 — Cleaning and transforming user input
```python
raw_input = "   MATHIAS   "
clean_name = raw_input.strip().title()
print(f"Cleaned: '{clean_name}'")
```
**Output:**
```
Cleaned: 'Mathias'
```
This exact pattern — `.strip()` then `.title()` or `.lower()` — is one of the most common things you'll do with real user input, because people type extra spaces and inconsistent capitalization constantly.

### Example 2 — Splitting and joining
```python
sentence = "Python is fun to learn"
words = sentence.split(" ")
print(words)

joined_with_dashes = "-".join(words)
print(joined_with_dashes)
```
**Output:**
```
['Python', 'is', 'fun', 'to', 'learn']
Python-is-fun-to-learn
```

### Example 3 — Searching inside strings
```python
email = "mathias@example.com"

if "@" in email:
    print("Looks like a valid email format")

print(email.find("@"))          # index where @ appears
print(email.endswith(".com"))   # True
```
**Output:**
```
Looks like a valid email format
8
True
```

## ✏️ Exercises

1. Take the string `"  Learn Python Today  "` and produce a clean version with no leading/trailing spaces, all lowercase.
2. Given `full_name = "Ihwe Mathias"`, use `.split()` to separate it into `first_name` and `last_name`, then print each separately.
3. Given a sentence, count how many times the letter `"a"` appears using `.count()`.
4. Take a comma-separated string of fruits, e.g. `"apple,banana,cherry"`, split it into a list, then join it back together with `" | "` as the separator instead of commas.
5. **Challenge:** Write a small program that takes an email address as input and prints `"Valid format"` if it contains `"@"` and ends with `.com`, or `"Invalid format"` otherwise.

---
⬅️ Previous: [06 — Strings](06-strings.md) | ➡️ Next: [08 — Numbers & Operators](08-numbers-and-operators.md)
