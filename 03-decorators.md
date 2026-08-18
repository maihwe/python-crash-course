# 03 — Decorators

## 📖 Lecture Notes

A **decorator** is a function that wraps another function, adding extra behavior *before, after, or around* it — without changing the original function's own code. If you've used `@property` in Section 7, you've already used a decorator without formally naming it as one.

### The key idea: functions can be passed around like any other value
Before decorators make sense, you need to accept that in Python, functions are just values — you can pass a function into another function, or return a function from a function.
```python
def shout(text):
    return text.upper()

def apply(func, value):
    return func(value)

print(apply(shout, "hello"))   # HELLO
```

### Building a decorator, step by step
A decorator is a function that takes a function in, and returns a **new** function that wraps the original.
```python
def my_decorator(func):
    def wrapper():
        print("Before the function runs")
        func()
        print("After the function runs")
    return wrapper

def say_hello():
    print("Hello!")

say_hello = my_decorator(say_hello)   # manually wrapping
say_hello()
```
**Output:**
```
Before the function runs
Hello!
After the function runs
```

### The `@` syntax (syntactic sugar)
Writing `func = decorator(func)` manually every time is repetitive. The `@` symbol does exactly that, automatically, right above the function definition:
```python
def my_decorator(func):
    def wrapper():
        print("Before the function runs")
        func()
        print("After the function runs")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")

say_hello()   # same output as before — @my_decorator did the wrapping for us
```

### Handling functions with arguments
Real functions usually take arguments, so a proper decorator's `wrapper` needs to accept and forward them using `*args` and `**kwargs` (from Section 4, Lesson 2):
```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__} with {args}, {kwargs}")
        result = func(*args, **kwargs)
        print(f"{func.__name__} finished")
        return result
    return wrapper

@my_decorator
def add(a, b):
    return a + b

print(add(3, 5))
```
**Output:**
```
Calling add with (3, 5), {}
add finished
8
```

### Common real-world use cases
- Logging when a function is called
- Timing how long a function takes to run
- Checking permissions/authentication before a function runs
- Caching results of expensive function calls

## 💻 Examples

### Example 1 — A simple logging decorator
```python
def log_call(func):
    def wrapper(*args, **kwargs):
        print(f"Running '{func.__name__}'...")
        return func(*args, **kwargs)
    return wrapper

@log_call
def greet(name):
    print(f"Hello, {name}!")

greet("Mathias")
```
**Output:**
```
Running 'greet'...
Hello, Mathias!
```

### Example 2 — A timing decorator
```python
import time

def time_it(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

@time_it
def slow_square(n):
    time.sleep(1)   # simulate slow work
    return n ** 2

print(slow_square(5))
```
**Output (timing will vary slightly):**
```
slow_square took 1.0002 seconds
25
```

### Example 3 — A decorator that checks a condition before allowing a function to run
```python
def require_positive(func):
    def wrapper(number):
        if number < 0:
            print("Error: number must be positive.")
            return None
        return func(number)
    return wrapper

@require_positive
def square_root_approx(number):
    return number ** 0.5

print(square_root_approx(16))
print(square_root_approx(-4))
```
**Output:**
```
4.0
Error: number must be positive.
None
```

## ✏️ Exercises

1. Write a decorator `shout_result` that takes a function returning a string, and converts the result to uppercase before returning it. Apply it to a simple `greet(name)` function.
2. Write a decorator `count_calls` that keeps track (using a variable in the enclosing scope) of how many times the decorated function has been called, printing the count each time.
3. Apply the `time_it` decorator from Example 2 to one of your own functions from an earlier section, and observe the timing output.
4. **Challenge:** Write a decorator `retry` that runs a function, and if it raises any exception, tries again up to 3 times before finally letting the error propagate. Test it on a function that randomly raises an error sometimes (hint: use `random.random() < 0.5` to simulate occasional failure) to see the retry behavior in action.

---
⬅️ Previous: [02 — Generators & Iterators](02-generators-and-iterators.md) | ➡️ Next: [04 — Regex & Datetime](04-regex-and-datetime.md)
