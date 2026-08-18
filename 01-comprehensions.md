# 01 — Comprehensions

## 📖 Lecture Notes

A **comprehension** is a compact, expressive way to build a list, dictionary, or set in a single line, instead of writing a full loop with `.append()`.

### The problem comprehensions solve
Compare these two equivalent pieces of code:
```python
# The "long way" with a loop
squares = []
for n in range(1, 6):
    squares.append(n ** 2)

# The comprehension way — same result, one line
squares = [n ** 2 for n in range(1, 6)]
```
Both produce `[1, 4, 9, 16, 25]`. Comprehensions aren't just shorter — once you're used to reading them, they're often *clearer*, because the intent ("build a list of squares") is visible immediately, without needing to trace the loop mentally.

### List comprehension syntax
```python
[expression for item in iterable]
```

### Adding a condition (filtering)
```python
evens = [n for n in range(1, 21) if n % 2 == 0]
```
Read this as: "for each `n` in `range(1, 21)`, if `n % 2 == 0`, include `n` in the new list."

### Adding an if/else (transforming, not just filtering)
```python
labels = ["even" if n % 2 == 0 else "odd" for n in range(1, 6)]
# ['odd', 'even', 'odd', 'even', 'odd']
```
Notice the `if/else` here sits *before* the `for` — this is different from the filtering version above, and it's a common point of confusion. Filtering `if` goes at the end; transforming `if/else` goes at the beginning, right after the expression.

### Dictionary comprehensions
```python
squares_dict = {n: n ** 2 for n in range(1, 6)}
# {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

### Set comprehensions
```python
unique_lengths = {len(word) for word in ["cat", "dog", "lion", "ox"]}
# {3, 4, 2}
```

### When NOT to use a comprehension
If the logic inside is complex — multiple conditions, nested loops that are hard to follow, or side effects like printing — a regular loop is more readable. Comprehensions are for building a new collection *simply*; don't force everything into one just because you can.

## 💻 Examples

### Example 1 — Filtering with a list comprehension
```python
numbers = [4, 7, 12, 15, 20, 3, 8]
big_numbers = [n for n in numbers if n > 10]
print(big_numbers)
```
**Output:**
```
[12, 15, 20]
```

### Example 2 — Transforming strings
```python
names = ["ada", "bola", "chidi"]
capitalized = [name.title() for name in names]
print(capitalized)
```
**Output:**
```
['Ada', 'Bola', 'Chidi']
```

### Example 3 — Dictionary comprehension from two lists
```python
names = ["Ada", "Bola", "Chidi"]
scores = [88, 72, 95]

results = {name: score for name, score in zip(names, scores)}
print(results)
```
**Output:**
```
{'Ada': 88, 'Bola': 72, 'Chidi': 95}
```
(`zip()` pairs up two lists element by element — well worth exploring further on your own.)

## ✏️ Exercises

1. Using a list comprehension, build a list of the cubes (`n ** 3`) of numbers 1 through 10.
2. Using a list comprehension with a filter, build a list of only the words longer than 4 letters from `["cat", "elephant", "dog", "giraffe", "ox"]`.
3. Using a dictionary comprehension, build a dictionary mapping each number from 1 to 5 to whether it's even (`True`/`False`).
4. Rewrite this loop as a single list comprehension:
   ```python
   result = []
   for word in ["apple", "banana", "kiwi"]:
       result.append(word.upper())
   ```
5. **Challenge:** Given a list of student dictionaries (`name`, `score`), use a list comprehension with a filter to build a list of just the **names** of students who scored 70 or above.

---
⬅️ Previous: [Section 7 — OOP](../07-oop/03-encapsulation-and-dunder-methods.md) | ➡️ Next: [02 — Generators & Iterators](02-generators-and-iterators.md)
