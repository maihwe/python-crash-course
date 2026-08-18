# 03 — Scope & Lambda Functions

## 📖 Lecture Notes

### Scope — where a variable "lives"
**Scope** determines where in your code a variable is accessible. Python has two main scopes you'll deal with as a beginner:

- **Local scope**: variables created *inside* a function only exist inside that function.
- **Global scope**: variables created *outside* any function are accessible everywhere (including inside functions, for reading).

```python
message = "I'm global"    # global scope

def show_message():
    print(message)          # can READ the global variable just fine

show_message()   # "I'm global"
```

But you **cannot modify** a global variable from inside a function just by assigning to it — Python assumes you're creating a new *local* variable instead:
```python
count = 0

def increment():
    count = count + 1   # ❌ UnboundLocalError — Python treats this `count` as local
    print(count)

increment()
```
To actually modify a global variable inside a function, you must explicitly declare it with the `global` keyword — though in practice, it's usually cleaner design to `return` a new value instead of relying on `global`.
```python
count = 0

def increment():
    global count
    count += 1

increment()
print(count)   # 1
```

**Best practice as a beginner:** prefer passing values in as parameters and getting results out via `return`, rather than reaching for `global`. It keeps functions predictable and easier to test.

### Lambda functions — small, throwaway functions
A **lambda** is a short, anonymous (unnamed) function, written in a single line. It's useful for small operations you need only once, often passed directly into another function.

```python
square = lambda x: x ** 2
print(square(5))   # 25
```
This is equivalent to:
```python
def square(x):
    return x ** 2
```

Lambdas are most commonly used with functions like `sorted()`, `map()`, and `filter()`, which expect a function as an argument:
```python
names = ["Chidi", "Ada", "Bolanle", "Eze"]
sorted_by_length = sorted(names, key=lambda name: len(name))
print(sorted_by_length)
```
**Output:**
```
['Eze', 'Ada', 'Chidi', 'Bolanle']
```

Lambdas are best kept **short and simple**. If the logic is more than one line of thinking, write a regular `def` function instead — it's more readable.

## 💻 Examples

### Example 1 — Local vs global
```python
x = 10   # global

def show_local():
    x = 5   # this is a completely different, local x
    print("Inside function:", x)

show_local()
print("Outside function:", x)
```
**Output:**
```
Inside function: 5
Outside function: 10
```

### Example 2 — Passing values in, returning values out (the recommended pattern)
```python
def calculate_total(price, quantity):
    return price * quantity

total = calculate_total(250, 4)
print(total)
```
**Output:**
```
1000
```

### Example 3 — Lambda with sorted()
```python
students = [
    {"name": "Ada", "score": 72},
    {"name": "Bola", "score": 95},
    {"name": "Chidi", "score": 60}
]

ranked = sorted(students, key=lambda s: s["score"], reverse=True)

for student in ranked:
    print(student["name"], student["score"])
```
**Output:**
```
Bola 95
Ada 72
Chidi 60
```

## ✏️ Exercises

1. Create a global variable `total = 0`. Write a function that tries to update it directly (without `global`) and observe the error. Then fix it using the `global` keyword.
2. Rewrite exercise 1 using the recommended pattern instead — no `global` keyword, just pass `total` in as a parameter and return the new value.
3. Write a lambda function that doubles a number, and test it with three different inputs.
4. Given a list of words, use `sorted()` with a `lambda` key to sort them by length, shortest to longest.
5. **Challenge:** Given a list of dictionaries representing products (`name`, `price`), use `sorted()` with a lambda to sort them from cheapest to most expensive, then print each product's name and price in order.

---
⬅️ Previous: [02 — Arguments & Parameters](02-arguments-and-parameters.md) | ➡️ Next: [04 — Recursion](04-recursion.md)
