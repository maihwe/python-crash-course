# 04 — `while` Loops

## 📖 Lecture Notes

A `for` loop repeats a fixed, known number of times. A **`while` loop** repeats *as long as a condition stays true* — useful when you don't know in advance how many times you'll need to loop.

### Basic syntax
```python
count = 0

while count < 5:
    print(count)
    count += 1
```
**Output:**
```
0
1
2
3
4
```

Notice the pattern: **1) set up a starting variable, 2) check the condition, 3) change the variable inside the loop so it eventually becomes false.** If you forget step 3, you get an **infinite loop** — one of the most common beginner bugs.

### The danger of infinite loops
```python
# ⚠️ DO NOT RUN — this loops forever, because count never changes
count = 0
while count < 5:
    print(count)
```
If your program ever seems "frozen" and won't finish, this is usually why. You can stop a runaway program in the terminal with `Ctrl + C`.

### `while True` with a `break`
Sometimes you want a loop that runs until something specific happens *inside* it — not based on a simple counter. `while True` creates a loop that runs forever, until a `break` statement inside it stops it manually. (We'll cover `break` fully in the next lesson.)
```python
while True:
    answer = input("Type 'quit' to stop: ")
    if answer == "quit":
        break
```

### `for` vs `while` — which to use?
- Use `for` when you know how many times to loop, or you're looping over a known collection (a string, a list, a range).
- Use `while` when the loop should continue based on a *condition*, and you don't know the exact number of repetitions ahead of time (e.g. "keep asking until the user enters a valid number").

## 💻 Examples

### Example 1 — Countdown
```python
count = 5

while count > 0:
    print(count)
    count -= 1

print("Liftoff!")
```
**Output:**
```
5
4
3
2
1
Liftoff!
```

### Example 2 — Validating input with a loop
```python
password = ""

while password != "python123":
    password = input("Enter the password: ")

print("Access granted!")
```
**Sample run:**
```
Enter the password: wrong
Enter the password: python123
Access granted!
```

### Example 3 — Accumulating until a limit
```python
total = 0
number = 1

while total < 50:
    total += number
    number += 1

print(f"Stopped at total = {total}")
```
**Output:**
```
Stopped at total = 55
```

## ✏️ Exercises

1. Write a `while` loop that prints numbers from 10 down to 1, then prints `"Go!"`.
2. Write a loop that keeps asking the user "What's the password?" until they type the correct one (`"letmein"`), then prints `"Welcome!"`.
3. Write a program that starts with `balance = 1000` and, using a `while` loop, subtracts `150` each iteration until the balance drops below `0`, printing the balance after each subtraction.
4. **Challenge — build a number guessing game:** Set a `secret_number = 7`. Use a `while True` loop to repeatedly ask the user to guess. If their guess is too high, print `"Too high!"`; too low, print `"Too low!"`; correct, print `"You got it!"` and use `break` to exit the loop (a small preview of the next lesson).

---
⬅️ Previous: [03 — for Loops](03-for-loops.md) | ➡️ Next: [05 — break, continue, pass](05-break-continue-pass.md)
