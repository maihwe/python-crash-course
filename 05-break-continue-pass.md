# 05 — `break`, `continue`, `pass`

## 📖 Lecture Notes

These three keywords give you fine-grained control over how a loop behaves, beyond just letting it run to completion naturally.

### `break` — exit the loop immediately
Stops the loop entirely, right where it is, and jumps to the code after the loop.
```python
for number in range(10):
    if number == 5:
        break
    print(number)
```
**Output:**
```
0
1
2
3
4
```
(It never prints 5 or beyond — the loop stopped completely.)

### `continue` — skip to the next iteration
Skips the rest of the *current* iteration and jumps straight to the next one — the loop keeps going, it just skips this one round.
```python
for number in range(10):
    if number % 2 == 0:
        continue
    print(number)
```
**Output:**
```
1
3
5
7
9
```
(Even numbers are skipped, but the loop keeps running through all 10.)

### `pass` — do nothing (a placeholder)
`pass` is a no-op — it literally does nothing. It exists because Python requires *something* inside any indented block; you can't leave an `if` or loop body completely empty. It's commonly used as a placeholder while you're planning code you haven't written yet.
```python
for number in range(5):
    if number == 3:
        pass   # TODO: handle this case later
    print(number)
```

### Quick comparison
| Keyword | Effect |
|---|---|
| `break` | Stops the loop completely |
| `continue` | Skips the rest of this iteration, loop continues |
| `pass` | Does nothing at all — just a placeholder |

## 💻 Examples

### Example 1 — Searching with break
```python
numbers = [4, 8, 15, 16, 23, 42]
target = 16

for num in numbers:
    if num == target:
        print(f"Found {target}!")
        break
    print(f"Checking {num}...")
```
**Output:**
```
Checking 4...
Checking 8...
Checking 15...
Found 16!
```

### Example 2 — Skipping unwanted values with continue
```python
for number in range(1, 21):
    if number % 3 != 0:
        continue
    print(number)
```
**Output:**
```
3
6
9
12
15
18
```
(Only multiples of 3 get printed — everything else is skipped via `continue`.)

### Example 3 — pass as an intentional placeholder
```python
for item in ["apple", "banana", "rock", "cherry"]:
    if item == "rock":
        pass   # not a fruit, but we're not handling this specially yet
    else:
        print(f"{item} is a fruit")
```
**Output:**
```
apple is a fruit
banana is a fruit
cherry is a fruit
```

## ✏️ Exercises

1. Loop through numbers 1 to 20, and use `break` to stop as soon as you hit the first number divisible by 7.
2. Loop through numbers 1 to 30, and use `continue` to skip and NOT print any number divisible by 5.
3. Write a loop over a list of usernames that stops (using `break`) as soon as it finds `"admin"`, printing each username checked along the way.
4. Write a loop over numbers 1–10 where, for now, you `pass` on any number greater than 5 (leaving a comment `# TODO: handle later`), and print all other numbers normally.
5. **Challenge:** Combine everything from Section 2 — write a program that loops through numbers 1 to 50. For each number: skip it (`continue`) if it's divisible by 3, stop entirely (`break`) if it's greater than 40, and otherwise print it.

---
⬅️ Previous: [04 — while Loops](04-while-loops.md) | ➡️ **Section Complete!** Next: [03 — Data Structures](../03-data-structures/01-lists.md)
