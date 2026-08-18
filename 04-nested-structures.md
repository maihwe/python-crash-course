# 04 — Nested Data Structures

## 📖 Lecture Notes

Real-world data is rarely flat. You'll constantly need **lists of dictionaries**, **dictionaries of lists**, or even **dictionaries of dictionaries** — this is called **nesting**.

### A list of dictionaries
This is one of the most common patterns you'll see in real applications — think of it as a small "table" of records.
```python
students = [
    {"name": "Ada", "score": 88},
    {"name": "Bola", "score": 72},
    {"name": "Chidi", "score": 95}
]
```
To access one student's score:
```python
print(students[0]["score"])   # 88 -- Ada's score
```

### A dictionary of lists
```python
class_groups = {
    "Python": ["Ada", "Chidi"],
    "Go": ["Bola", "David"]
}
```
```python
print(class_groups["Python"])          # ['Ada', 'Chidi']
print(class_groups["Python"][0])        # 'Ada'
```

### A dictionary of dictionaries
```python
users = {
    "u001": {"name": "Ada", "role": "admin"},
    "u002": {"name": "Bola", "role": "viewer"}
}
```
```python
print(users["u001"]["name"])   # 'Ada'
```

### Looping through nested structures
```python
for student in students:
    print(f"{student['name']} scored {student['score']}")
```

### A key mental model
When working with nested data, read it **one layer at a time**, from the outside in. Ask yourself: "What type is this outer thing? A list or a dict?" Then: "What type is *inside* each item?" This is exactly how you'll approach real API responses and JSON data later in the curriculum.

## 💻 Examples

### Example 1 — Looping through a list of dictionaries
```python
students = [
    {"name": "Ada", "score": 88},
    {"name": "Bola", "score": 72},
    {"name": "Chidi", "score": 95}
]

for student in students:
    print(f"{student['name']}: {student['score']}")
```
**Output:**
```
Ada: 88
Bola: 72
Chidi: 95
```

### Example 2 — Accessing a dictionary of lists
```python
class_groups = {
    "Python": ["Ada", "Chidi"],
    "Go": ["Bola", "David"]
}

for course, names in class_groups.items():
    print(f"{course} students: {', '.join(names)}")
```
**Output:**
```
Python students: Ada, Chidi
Go students: Bola, David
```

### Example 3 — A more realistic nested structure
```python
company = {
    "name": "Obi LGA Systems",
    "departments": [
        {"name": "HR", "staff_count": 4},
        {"name": "IT", "staff_count": 7}
    ]
}

print(company["name"])

for dept in company["departments"]:
    print(f"{dept['name']} has {dept['staff_count']} staff")
```
**Output:**
```
Obi LGA Systems
HR has 4 staff
IT has 7 staff
```

## ✏️ Exercises

1. Build a list of 3 dictionaries, each representing a book with keys `title` and `author`. Loop through and print each in the format `"<title> by <author>"`.
2. Build a dictionary of lists representing three departments and their employees (like the `class_groups` example). Print the full employee list for one specific department.
3. Given the `students` list from Example 1, write a loop that finds and prints the name of the student with the **highest** score (hint: track a `highest_score` and `highest_name` variable as you loop, updating them when you find something higher).
4. **Challenge:** Build a nested structure representing a small store: a dictionary where each key is a product name, and each value is another dictionary with `price` and `quantity`. Write a loop that calculates and prints the **total value** of the entire inventory (`price * quantity` for each product, summed together).

---
⬅️ Previous: [03 — Dictionaries](03-dictionaries.md) | ➡️ **Section Complete!** Next: [04 — Functions](../04-functions/01-defining-functions.md)
