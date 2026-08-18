# 02 — File Handling

## 📖 Lecture Notes

So far, all your data has disappeared the moment your program finished running. To make data **persist**, you need to read from and write to files on disk.

### Opening a file
Python's built-in `open()` function opens a file, and returns a file object you can read from or write to.
```python
file = open("notes.txt", "r")   # "r" = read mode
content = file.read()
file.close()                      # important: always close what you open
```

### The `with` statement (the preferred way)
Manually calling `.close()` is easy to forget — and if your program crashes before it, the file can be left open incorrectly. The `with` statement handles closing automatically, even if an error occurs inside the block. **Always prefer this pattern.**
```python
with open("notes.txt", "r") as file:
    content = file.read()
# file is automatically closed here, even if something went wrong above
```

### File modes

| Mode | Meaning |
|---|---|
| `"r"` | Read (file must already exist) |
| `"w"` | Write (creates the file if missing, **overwrites** if it exists) |
| `"a"` | Append (creates the file if missing, adds to the end if it exists) |
| `"r+"` | Read and write |

### Reading a file, three ways
```python
with open("notes.txt", "r") as file:
    content = file.read()        # whole file as one string

with open("notes.txt", "r") as file:
    lines = file.readlines()      # list of lines (each including \n)

with open("notes.txt", "r") as file:
    for line in file:              # loop line-by-line (most memory-efficient)
        print(line.strip())
```

### Writing to a file
```python
with open("notes.txt", "w") as file:
    file.write("First line\n")
    file.write("Second line\n")
```
⚠️ `"w"` mode **erases the existing content first**. If you want to add to the end without erasing, use `"a"` (append) instead.

## 💻 Examples

### Example 1 — Writing to a new file
```python
with open("diary.txt", "w") as file:
    file.write("Today I learned about file handling in Python.\n")
    file.write("It felt satisfying to save real data for the first time.\n")

print("Saved!")
```
**Output:**
```
Saved!
```
(Check your folder — a real `diary.txt` file now exists with that content.)

### Example 2 — Reading a file back
```python
with open("diary.txt", "r") as file:
    content = file.read()

print(content)
```
**Output:**
```
Today I learned about file handling in Python.
It felt satisfying to save real data for the first time.
```

### Example 3 — Appending without erasing
```python
with open("diary.txt", "a") as file:
    file.write("Adding one more entry without losing the old ones.\n")

with open("diary.txt", "r") as file:
    for line in file:
        print(line.strip())
```
**Output:**
```
Today I learned about file handling in Python.
It felt satisfying to save real data for the first time.
Adding one more entry without losing the old ones.
```

## ✏️ Exercises

1. Write a program that creates a file `todo.txt` and writes 3 tasks into it, one per line.
2. Write a program that reads `todo.txt` back and prints each task with a number in front of it (e.g. `"1. Buy groceries"`).
3. Write a program that appends a 4th task to `todo.txt` without erasing the first 3, then reads and prints the full updated list.
4. Write a program that reads a file line-by-line and counts how many lines it has, printing `"This file has N lines."`
5. **Challenge:** Write a simple "note-taking" program using a `while True` loop: repeatedly ask the user for a note, append each one to `notes.txt`, and stop when they type `"done"`. Then read and print the whole file at the end.

---
⬅️ Previous: [01 — Modules & Imports](01-modules-and-imports.md) | ➡️ Next: [03 — JSON & CSV](03-json-and-csv.md)
