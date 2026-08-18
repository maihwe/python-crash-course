# 01 — Defining Functions

## 📖 Lecture Notes

A **function** is a reusable, named block of code. Instead of copy-pasting the same logic everywhere, you write it once and *call* it whenever you need it. This is one of the most important habits in programming: **don't repeat yourself (DRY)**.

### Defining a function
```python
def greet():
    print("Hello there!")
```
- `def` starts a function definition.
- `greet` is the function's name.
- `()` holds any inputs (empty here).
- The indented block is the function's **body** — the code that runs when it's called.

### Calling a function
Defining a function doesn't run it — you have to **call** it by name, followed by parentheses:
```python
greet()   # this actually runs the code inside
```

### Functions with parameters
A **parameter** is an input the function expects. When you call the function, you provide an **argument** — the actual value.
```python
def greet(name):
    print(f"Hello, {name}!")

greet("Mathias")   # "Mathias" is the argument
```

### Functions that return a value
So far, our functions just print. Often, you want a function to **compute** something and hand the result back, so you can use it elsewhere. That's what `return` does.
```python
def add(a, b):
    return a + b

result = add(3, 5)
print(result)   # 8
```
Once `return` runs, the function immediately stops — any code after it in the function body never runs.

### `print()` vs `return` — a critical distinction
This trips up nearly every beginner at some point:
```python
def add_v1(a, b):
    print(a + b)     # displays the result, but gives nothing back

def add_v2(a, b):
    return a + b     # hands the result back, to be stored/used

x = add_v1(2, 3)   # prints "5", but x is None!
y = add_v2(2, 3)   # nothing is printed, but y is 5
```
Use `print()` when you just want to *display* something. Use `return` when you need the *value itself* to do more with later.

## 💻 Examples

### Example 1 — A simple no-input function
```python
def show_menu():
    print("1. Coffee")
    print("2. Tea")
    print("3. Juice")

show_menu()
```
**Output:**
```
1. Coffee
2. Tea
3. Juice
```

### Example 2 — A function with parameters and a return value
```python
def square(number):
    return number ** 2

result = square(6)
print(f"6 squared is {result}")
```
**Output:**
```
6 squared is 36
```

### Example 3 — Calling a function multiple times with different inputs
```python
def is_even(number):
    return number % 2 == 0

print(is_even(4))    # True
print(is_even(7))    # False
print(is_even(10))   # True
```

## ✏️ Exercises

1. Write a function `say_hello()` that prints `"Hello, World!"`, and call it.
2. Write a function `greet(name)` that takes a name and prints a personalized greeting. Call it with two different names.
3. Write a function `add(a, b)` that **returns** the sum of two numbers (don't print inside the function — store the result in a variable and print that instead).
4. Write a function `is_adult(age)` that returns `True` if `age >= 18`, otherwise `False`. Test it with three different ages.
5. **Challenge:** Write a function `celsius_to_fahrenheit(celsius)` that returns the Fahrenheit equivalent using the formula `F = C * 9/5 + 32`. Test it with `0`, `100`, and `37` and print each result in a readable sentence.

---
⬅️ Previous: [Section 3 — Data Structures](../03-data-structures/04-nested-structures.md) | ➡️ Next: [02 — Arguments & Parameters](02-arguments-and-parameters.md)
