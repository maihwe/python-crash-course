# 03 — `for` Loops

## 📖 Lecture Notes

A **loop** lets you repeat code without copy-pasting it over and over. A `for` loop repeats a block of code **once for each item** in a sequence (like a string, a list, or a range of numbers).

### Basic syntax
```python
for item in sequence:
    # this runs once per item
    print(item)
```

### Looping over a string
Since a string is a sequence of characters, you can loop over it directly:
```python
for letter in "cat":
    print(letter)
```
**Output:**
```
c
a
t
```

### The `range()` function
When you want to repeat something a specific number of times, `range()` generates a sequence of numbers to loop over.

```python
range(5)          # 0, 1, 2, 3, 4        (stops before 5)
range(2, 6)        # 2, 3, 4, 5           (start, stop)
range(0, 10, 2)    # 0, 2, 4, 6, 8        (start, stop, step)
```

```python
for i in range(5):
    print(i)
```
**Output:**
```
0
1
2
3
4
```

### Looping with an index using `enumerate()`
When you need both the item *and* its position, `enumerate()` is the clean way to get both without manually tracking a counter.
```python
fruits = ["apple", "banana", "cherry"]

for index, fruit in enumerate(fruits):
    print(index, fruit)
```
**Output:**
```
0 apple
1 banana
2 cherry
```

## 💻 Examples

### Example 1 — Repeating an action a fixed number of times
```python
for i in range(3):
    print("Practicing Python!")
```
**Output:**
```
Practicing Python!
Practicing Python!
Practicing Python!
```

### Example 2 — Looping with the counter itself
```python
for number in range(1, 6):
    print(f"Count: {number}")
```
**Output:**
```
Count: 1
Count: 2
Count: 3
Count: 4
Count: 5
```

### Example 3 — Building a sum with a running total
```python
total = 0

for number in range(1, 11):
    total += number

print(f"Sum of 1 to 10 is: {total}")
```
**Output:**
```
Sum of 1 to 10 is: 55
```
This pattern — start a variable at `0` (or `1` for products), then update it inside the loop — is one of the most important loop patterns you'll use constantly. It's called an **accumulator**.

## ✏️ Exercises

1. Write a `for` loop that prints the numbers from 1 to 10.
2. Write a `for` loop that prints only the *even* numbers from 1 to 20 (hint: use `range()`'s step argument, or check with `%` inside the loop).
3. Given `name = "Mathias"`, loop through each character and print it on its own line, along with its index (use `enumerate`).
4. Write a loop that calculates the sum of all numbers from 1 to 100 using the accumulator pattern.
5. **Challenge:** Write a loop that builds and prints a multiplication table for the number 7, from `7 x 1` to `7 x 12`, formatted like:
   ```
   7 x 1 = 7
   7 x 2 = 14
   ...
   ```

---
⬅️ Previous: [02 — Comparison & Logical Operators](02-comparison-logical-operators.md) | ➡️ Next: [04 — while Loops](04-while-loops.md)
