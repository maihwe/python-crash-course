# 03 — Dictionaries

## 📖 Lecture Notes

A **dictionary** stores data as **key–value pairs**, rather than by numeric position like a list. Think of it like a real dictionary: you look up a *word* (the key) to find its *definition* (the value).

```python
person = {
    "name": "Mathias",
    "age": 25,
    "city": "Ibadan"
}
```

### Accessing values
```python
print(person["name"])     # "Mathias"
```
Accessing a key that doesn't exist raises a `KeyError`. To avoid crashing, use `.get()`, which returns `None` (or a default you specify) instead of erroring:
```python
print(person.get("job"))              # None
print(person.get("job", "Unknown"))   # "Unknown"
```

### Adding and updating values
```python
person["job"] = "Developer"     # adds a new key
person["age"] = 26              # updates an existing key
```

### Removing values
```python
del person["city"]              # removes the key entirely
person.pop("job")               # removes and returns the value
```

### Looping over a dictionary
```python
for key in person:
    print(key, "->", person[key])

# Or, more directly:
for key, value in person.items():
    print(key, "->", value)
```

### Useful dictionary methods

| Method | What it does |
|---|---|
| `.keys()` | All keys |
| `.values()` | All values |
| `.items()` | All key-value pairs (as tuples) |
| `.get(key, default)` | Safe lookup, no crash on missing key |
| `key in dict` | Checks if a key exists |

## 💻 Examples

### Example 1 — Building and reading a profile
```python
student = {
    "name": "Chidi",
    "course": "Backend Development",
    "score": 88
}

print(f"{student['name']} is studying {student['course']}")
print(f"Score: {student['score']}")
```
**Output:**
```
Chidi is studying Backend Development
Score: 88
```

### Example 2 — Safe access with .get()
```python
inventory = {"apples": 10, "bananas": 5}

print(inventory.get("apples"))            # 10
print(inventory.get("mangoes"))           # None
print(inventory.get("mangoes", 0))        # 0  -- a sensible default
```

### Example 3 — Looping over key-value pairs
```python
prices = {"coffee": 500, "tea": 300, "juice": 700}

for item, price in prices.items():
    print(f"{item.title()}: ₦{price}")
```
**Output:**
```
Coffee: ₦500
Tea: ₦300
Juice: ₦700
```

## ✏️ Exercises

1. Create a dictionary representing yourself, with keys `name`, `age`, and `role`. Print each value using key access.
2. Add a new key `location` to your dictionary, then update the value of `age` to a different number.
3. Given `stock = {"pen": 20, "pencil": 15, "eraser": 8}`, write a loop that prints each item and how many are in stock, formatted like `"pen: 20 in stock"`.
4. Use `.get()` to safely check if `"marker"` exists in the `stock` dictionary above, printing `"Not in stock"` if it's missing, without causing a crash.
5. **Challenge:** Build a small "word counter." Given a sentence, split it into words, then loop through them and build a dictionary where each word is a key and the value is how many times it appears. (Hint: use `.get(word, 0) + 1` inside the loop to handle both new and repeated words.)

---
⬅️ Previous: [02 — Tuples & Sets](02-tuples-and-sets.md) | ➡️ Next: [04 — Nested Data Structures](04-nested-structures.md)
