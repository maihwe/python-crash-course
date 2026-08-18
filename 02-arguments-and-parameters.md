# 02 — Arguments & Parameters

## 📖 Lecture Notes

Functions can accept inputs in several flexible ways. Understanding these options lets you design functions that are easy to call correctly.

### Positional arguments
The default way — arguments are matched to parameters **by order**.
```python
def introduce(name, age):
    print(f"{name} is {age} years old")

introduce("Mathias", 25)   # name="Mathias", age=25
```

### Keyword arguments
You can also pass arguments by explicitly naming the parameter, in any order:
```python
introduce(age=25, name="Mathias")   # order doesn't matter here
```
This makes function calls more readable, especially when there are several parameters.

### Default parameter values
You can give a parameter a default value, making it **optional** when calling the function.
```python
def introduce(name, age=18):
    print(f"{name} is {age} years old")

introduce("Mathias", 25)   # uses 25
introduce("Ada")            # uses the default, 18
```
⚠️ Parameters with defaults **must come after** parameters without defaults in the function definition.

### `*args` — accepting any number of positional arguments
Sometimes you don't know in advance how many arguments will be passed. `*args` collects them all into a tuple.
```python
def total(*numbers):
    return sum(numbers)

print(total(1, 2, 3))         # 6
print(total(10, 20, 30, 40))  # 100
```

### `**kwargs` — accepting any number of keyword arguments
Similarly, `**kwargs` collects any number of named arguments into a dictionary.
```python
def print_profile(**details):
    for key, value in details.items():
        print(f"{key}: {value}")

print_profile(name="Mathias", role="developer", country="Nigeria")
```

You'll see `*args` and `**kwargs` often in real-world code, especially in libraries and frameworks — they let a function stay flexible about what it accepts.

## 💻 Examples

### Example 1 — Default parameters
```python
def make_coffee(size="medium", sugar=True):
    sugar_text = "with sugar" if sugar else "without sugar"
    print(f"One {size} coffee, {sugar_text}")

make_coffee()
make_coffee("large")
make_coffee(size="small", sugar=False)
```
**Output:**
```
One medium coffee, with sugar
One large coffee, with sugar
One small coffee, without sugar
```

### Example 2 — *args for flexible input
```python
def average(*numbers):
    return sum(numbers) / len(numbers)

print(average(4, 8))
print(average(1, 2, 3, 4, 5))
```
**Output:**
```
6.0
3.0
```

### Example 3 — **kwargs for flexible named input
```python
def build_profile(**info):
    profile = {}
    for key, value in info.items():
        profile[key] = value
    return profile

user = build_profile(name="Ada", age=22, city="Lagos")
print(user)
```
**Output:**
```
{'name': 'Ada', 'age': 22, 'city': 'Lagos'}
```

## ✏️ Exercises

1. Write a function `describe_pet(name, animal_type="dog")` with a default value. Call it once without specifying `animal_type`, and once overriding it to `"cat"`.
2. Write a function `total_cost(*prices)` that accepts any number of prices and returns their sum. Call it with 2 prices, then with 5.
3. Write a function `print_details(**kwargs)` that prints each key-value pair passed to it in the format `"<key>: <value>"`. Call it with at least 3 different keyword arguments.
4. Rewrite a function call using keyword arguments instead of positional ones for clarity, for a function with at least 3 parameters of your own design.
5. **Challenge:** Write a function `order_summary(customer, *items, **extras)` that accepts a customer name, any number of ordered items, and any number of extra details (like `discount=10`). Have it print a clean summary combining all three types of input.

---
⬅️ Previous: [01 — Defining Functions](01-defining-functions.md) | ➡️ Next: [03 — Scope & Lambda Functions](03-scope-and-lambda.md)
