# 04 — Regular Expressions & Datetime

## 📖 Lecture Notes

### Regular expressions (regex) — pattern matching in text
A **regular expression** is a mini-language for describing patterns in text — used for validating formats (emails, phone numbers), searching, and replacing. Python's `re` module provides this functionality.

```python
import re

pattern = r"\d+"          # matches one or more digits
text = "I have 3 cats and 12 dogs"

matches = re.findall(pattern, text)
print(matches)   # ['3', '12']
```
Note the `r` before the string — it marks a **raw string**, which prevents Python from interpreting backslashes as escape sequences (important, since regex uses backslashes heavily for its own syntax).

### Common regex building blocks

| Pattern | Matches |
|---|---|
| `\d` | Any digit (0–9) |
| `\w` | Any word character (letters, digits, underscore) |
| `\s` | Any whitespace character |
| `.` | Any character except newline |
| `+` | One or more of the previous pattern |
| `*` | Zero or more of the previous pattern |
| `?` | Zero or one of the previous pattern (optional) |
| `^` | Start of the string |
| `$` | End of the string |

### Key `re` functions
```python
re.search(pattern, text)   # finds the FIRST match anywhere, or None
re.findall(pattern, text)  # finds ALL matches, as a list
re.match(pattern, text)    # checks if the pattern matches at the START of the string
re.sub(pattern, repl, text) # replaces matches with repl
```

```python
email = "contact me at mathias@example.com please"
match = re.search(r"[\w.]+@[\w.]+", email)
if match:
    print(match.group())   # mathias@example.com
```

Regex is powerful but easy to overuse — for simple checks (like "does this string contain '@'"), plain string methods from Section 1 are often clearer. Reach for regex when the pattern is genuinely complex.

### The `datetime` module — working with dates and times
```python
from datetime import datetime, timedelta

now = datetime.now()
print(now)                       # current date & time
print(now.year, now.month, now.day)

formatted = now.strftime("%Y-%m-%d")   # format as a string
print(formatted)                          # e.g. "2026-08-18"
```

### Doing date math
```python
from datetime import datetime, timedelta

today = datetime.now()
next_week = today + timedelta(days=7)
print(next_week.strftime("%Y-%m-%d"))
```

### Parsing a string into a date
```python
from datetime import datetime

date_string = "2026-03-28"
parsed = datetime.strptime(date_string, "%Y-%m-%d")
print(parsed.year)   # 2026
```
**Memory trick:** `strftime` = "string **f**rom time" (date object → string). `strptime` = "string **p**arse time" (string → date object).

## 💻 Examples

### Example 1 — Validating a simple pattern
```python
import re

usernames = ["ada_23", "b0la!", "chidi_dev"]

for username in usernames:
    if re.match(r"^\w+$", username):
        print(f"{username}: valid")
    else:
        print(f"{username}: invalid")
```
**Output:**
```
ada_23: valid
b0la!: invalid
chidi_dev: valid
```

### Example 2 — Extracting all numbers from text
```python
import re

text = "Order #1023 shipped 5 items, total $89.99"
numbers = re.findall(r"\d+\.?\d*", text)
print(numbers)
```
**Output:**
```
['1023', '5', '89.99']
```

### Example 3 — Calculating someone's age from a birth date
```python
from datetime import datetime

birth_date = datetime.strptime("2001-06-15", "%Y-%m-%d")
today = datetime.now()

age = today.year - birth_date.year
if (today.month, today.day) < (birth_date.month, birth_date.day):
    age -= 1   # birthday hasn't happened yet this year

print(f"Age: {age}")
```

## ✏️ Exercises

1. Given a string of mixed text, use `re.findall(r"\d+", text)` to extract every number in it.
2. Write a regex pattern that checks whether a string looks like a simple email (contains `@` and a `.` after it), and test it on 3 example strings, some valid, some not.
3. Get the current date and time using `datetime.now()`, then format it as `"DD/MM/YYYY"` using `.strftime()`.
4. Given a project deadline of `"2026-12-01"`, parse it with `strptime`, then calculate and print how many days remain until that date compared to today (hint: subtracting two `datetime` objects gives you a `timedelta`, which has a `.days` attribute).
5. **Challenge:** Write a small "form validator." Given a dictionary with `email` and `phone` keys, use regex to check: the email contains `@` and a domain with a dot, and the phone number contains only digits and is at least 10 characters long. Print `"Valid"` or a specific reason it's invalid for each field.

---
⬅️ Previous: [03 — Decorators](03-decorators.md) | ➡️ **Section Complete!** Next: [09 — Projects & Next Steps](../09-projects/01-mini-projects.md)
