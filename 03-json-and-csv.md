# 03 — JSON & CSV

## 📖 Lecture Notes

Plain text files are fine for simple notes, but most real applications need to store **structured** data — and two formats dominate: **JSON** and **CSV**.

### JSON — JavaScript Object Notation
JSON is the standard format for structured data exchange (APIs, config files, saved application state). It maps almost perfectly onto Python's dictionaries and lists.

```python
import json

data = {"name": "Mathias", "age": 25, "skills": ["Go", "Python"]}

# Writing (Python object -> JSON file)
with open("profile.json", "w") as file:
    json.dump(data, file, indent=4)

# Reading (JSON file -> Python object)
with open("profile.json", "r") as file:
    loaded = json.load(file)

print(loaded["name"])   # "Mathias"
```

Two related functions work with JSON as *strings* rather than files — useful when data comes from an API response instead of a file:
```python
json_string = json.dumps(data)     # Python object -> JSON string
python_obj = json.loads(json_string)  # JSON string -> Python object
```

**Memory trick:** `dump`/`load` = files. `dumps`/`loads` = strings (the "s" stands for string).

### CSV — Comma-Separated Values
CSV is the standard format for simple tabular data — think spreadsheets. Each line is a row; commas separate the columns.

```python
import csv

# Writing
with open("students.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerow(["name", "score"])       # header row
    writer.writerow(["Ada", 88])
    writer.writerow(["Bola", 72])

# Reading
with open("students.csv", "r") as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)
```

For more convenient reading, `csv.DictReader` turns each row into a dictionary using the header row as keys:
```python
with open("students.csv", "r") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(row["name"], row["score"])
```

## 💻 Examples

### Example 1 — Saving and loading a JSON profile
```python
import json

profile = {"name": "Mathias", "role": "developer", "years_experience": 3}

with open("profile.json", "w") as file:
    json.dump(profile, file, indent=4)

with open("profile.json", "r") as file:
    loaded_profile = json.load(file)

print(loaded_profile)
```
**Output:**
```
{'name': 'Mathias', 'role': 'developer', 'years_experience': 3}
```

### Example 2 — Working with a JSON string (like an API response)
```python
import json

api_response = '{"status": "ok", "count": 3}'
data = json.loads(api_response)

print(data["status"])   # ok
print(data["count"])     # 3
```

### Example 3 — Writing and reading a CSV file
```python
import csv

with open("scores.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerow(["name", "score"])
    writer.writerow(["Chidi", 95])
    writer.writerow(["Eze", 61])

with open("scores.csv", "r") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(f"{row['name']} scored {row['score']}")
```
**Output:**
```
Chidi scored 95
Eze scored 61
```

## ✏️ Exercises

1. Create a dictionary representing a small product (`name`, `price`, `in_stock`), save it to `product.json`, then read it back and print it.
2. Given the JSON string `'{"city": "Ibadan", "population": 3600000}'`, parse it using `json.loads()` and print both values.
3. Write a CSV file `contacts.csv` with columns `name` and `phone`, containing 3 sample contacts. Then read and print each one using `csv.DictReader`.
4. **Challenge:** Build a small "student record" tool: store a list of student dictionaries (`name`, `score`) as JSON in `students.json`. Write a second piece of code that reads the file back, calculates the class average score, and prints it.

---
⬅️ Previous: [02 — File Handling](02-file-handling.md) | ➡️ **Section Complete!** Next: [06 — Error Handling](../06-error-handling/01-exceptions.md)
