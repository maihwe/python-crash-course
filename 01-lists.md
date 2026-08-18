# 01 — Lists

## 📖 Lecture Notes

A **list** is an ordered, changeable collection of items, written with square brackets. Lists can hold any type of value, even a mix of types (though in practice, you'll usually keep one type per list).

```python
fruits = ["apple", "banana", "cherry"]
numbers = [1, 2, 3, 4, 5]
mixed = ["Mathias", 25, True]
```

### Indexing and slicing (same rules as strings)
```python
fruits[0]     # "apple"  (first item)
fruits[-1]    # "cherry" (last item)
fruits[0:2]   # ["apple", "banana"]
```

### Lists are mutable
Unlike strings, lists **can** be changed after creation:
```python
fruits[0] = "avocado"
print(fruits)   # ["avocado", "banana", "cherry"]
```

### Common list operations

| Operation | What it does | Example |
|---|---|---|
| `.append(x)` | Adds `x` to the end | `fruits.append("mango")` |
| `.insert(i, x)` | Inserts `x` at index `i` | `fruits.insert(1, "kiwi")` |
| `.remove(x)` | Removes the first match of `x` | `fruits.remove("banana")` |
| `.pop()` | Removes & returns the last item (or at a given index) | `fruits.pop()` |
| `.sort()` | Sorts the list in place | `numbers.sort()` |
| `.reverse()` | Reverses the list in place | `numbers.reverse()` |
| `len(list)` | Number of items | `len(fruits)` |
| `x in list` | Checks membership | `"apple" in fruits` |

### Looping over a list
```python
for fruit in fruits:
    print(fruit)
```

## 💻 Examples

### Example 1 — Building and modifying a list
```python
tasks = ["Buy groceries", "Clean house"]
tasks.append("Write code")
tasks.insert(1, "Call mom")

print(tasks)
```
**Output:**
```
['Buy groceries', 'Call mom', 'Clean house', 'Write code']
```

### Example 2 — Removing items
```python
numbers = [10, 20, 30, 40, 50]
numbers.remove(30)      # removes the value 30
last = numbers.pop()    # removes & returns the last item (50)

print(numbers)
print(f"Removed: {last}")
```
**Output:**
```
[10, 20, 40]
Removed: 50
```

### Example 3 — Sorting and checking membership
```python
scores = [88, 45, 97, 62, 71]
scores.sort()
print(scores)

if 97 in scores:
    print("High score found!")

print(f"Total items: {len(scores)}")
```
**Output:**
```
[45, 62, 71, 88, 97]
High score found!
Total items: 5
```

## ✏️ Exercises

1. Create a list of 5 of your favorite movies. Print the first and last one using indexing.
2. Add a 6th movie to the end using `.append()`, then insert a 7th movie at position 2 using `.insert()`.
3. Remove one movie from the list using `.remove()`, then print the final list and its length.
4. Given `numbers = [5, 3, 8, 1, 9, 2]`, sort it, then print the smallest and largest values (hint: after sorting, they're at index `0` and `-1`).
5. **Challenge:** Write a loop that goes through a list of numbers and builds two *new* lists: one containing only the even numbers, one containing only the odd numbers. Print both lists at the end.

---
⬅️ Previous: [Section 2 — Control Flow](../02-control-flow/05-break-continue-pass.md) | ➡️ Next: [02 — Tuples & Sets](02-tuples-and-sets.md)
