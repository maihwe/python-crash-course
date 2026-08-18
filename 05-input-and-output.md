# 05 — Input & Output

## 📖 Lecture Notes

So far, your programs have only produced **output** (via `print()`). Real programs usually also need **input** — data from the person using the program.

Python's built-in `input()` function pauses your program, waits for the user to type something and press Enter, and then returns whatever they typed **as a string**.

```python
name = input("What is your name? ")
```

### The most important rule about `input()`
**`input()` always returns a string** — even if the user types a number. If you need it as a number, you must convert it yourself (we'll cover conversion fully in Lesson 10, but here's a preview):

```python
age = input("How old are you? ")   # this is a string, e.g. "25"
age = int(age)                       # now it's an integer, 25
```

### Combining input and print
This is the core loop of almost every simple program: **ask → receive → process → respond.**

```python
name = input("Enter your name: ")
print("Hello,", name + "!")
```

## 💻 Examples

### Example 1 — Basic input
```python
name = input("What is your name? ")
print("Nice to meet you,", name)
```
**Sample run:**
```
What is your name? Mathias
Nice to meet you, Mathias
```

### Example 2 — Input as a number
```python
age = input("How old are you? ")
age = int(age)
next_year = age + 1
print("Next year you'll be", next_year)
```
**Sample run:**
```
How old are you? 25
Next year you'll be 26
```

Try removing `age = int(age)` and see what error Python gives you when it tries to add `1` to a string. Understanding that error is one of the most useful things a beginner can learn early.

### Example 3 — Multiple inputs
```python
first_name = input("First name: ")
last_name = input("Last name: ")
full_name = first_name + " " + last_name
print("Welcome,", full_name)
```
**Sample run:**
```
First name: Ihwe
Last name: Mathias
Welcome, Ihwe Mathias
```

## ✏️ Exercises

1. Ask the user for their favorite food and print `"<food> sounds delicious!"`.
2. Ask the user for two numbers (as separate `input()` calls), convert both to `int`, and print their sum.
3. Ask the user for their name and their city, then print a single sentence combining both, e.g. `"Mathias lives in Lagos."`
4. **Challenge — spot the bug:** The following code crashes. Without running it first, read it and predict what error will occur and why. Then run it to confirm, and fix it.
   ```python
   birth_year = input("What year were you born? ")
   current_year = 2026
   age = current_year - birth_year
   print("You are", age, "years old")
   ```

---
⬅️ Previous: [04 — print() Function](04-print-function.md) | ➡️ Next: [06 — Strings](06-strings.md)
