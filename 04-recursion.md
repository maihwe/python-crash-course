# 04 — Recursion

## 📖 Lecture Notes

**Recursion** is when a function calls *itself* to solve a smaller version of the same problem, until it reaches a simple case it can answer directly.

Every recursive function needs two parts:
1. **Base case** — the simple condition where the function stops calling itself and returns a direct answer.
2. **Recursive case** — where the function calls itself with a smaller/simpler input, moving toward the base case.

Without a proper base case, a recursive function will call itself forever, eventually crashing with a `RecursionError`.

### A classic example: factorial
Factorial of `n` (written `n!`) means `n * (n-1) * (n-2) * ... * 1`.
```python
def factorial(n):
    if n == 0 or n == 1:      # base case
        return 1
    return n * factorial(n - 1)   # recursive case
```

Tracing `factorial(4)`:
```
factorial(4) = 4 * factorial(3)
             = 4 * (3 * factorial(2))
             = 4 * (3 * (2 * factorial(1)))
             = 4 * (3 * (2 * 1))
             = 24
```

### Recursion vs loops
Anything recursion can do, a loop can usually also do — and loops are often more efficient in Python, since deep recursion can hit Python's recursion limit and is generally slower. Recursion shines when a problem is naturally defined in terms of smaller versions of itself — like navigating nested folders, or certain tree/graph structures you'll encounter later. As a beginner, the goal is to *understand* recursion, not necessarily to reach for it constantly.

## 💻 Examples

### Example 1 — Factorial
```python
def factorial(n):
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))   # 120
```

### Example 2 — Sum of a list, recursively
```python
def recursive_sum(numbers):
    if len(numbers) == 0:        # base case: empty list
        return 0
    return numbers[0] + recursive_sum(numbers[1:])   # first item + sum of the rest

print(recursive_sum([1, 2, 3, 4, 5]))   # 15
```

### Example 3 — Fibonacci sequence
```python
def fibonacci(n):
    if n <= 1:                          # base case
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)   # recursive case

for i in range(8):
    print(fibonacci(i), end=" ")
```
**Output:**
```
0 1 1 2 3 5 8 13
```

## ✏️ Exercises

1. Write a recursive function `count_down(n)` that prints numbers from `n` down to `1`, then prints `"Liftoff!"`.
2. Trace `factorial(4)` by hand on paper (or in a comment) before running the code, listing each recursive call. Then run the actual code to confirm your trace was correct.
3. Write a recursive function `power(base, exponent)` that calculates `base ** exponent` without using the `**` operator (hint: the base case is `exponent == 0`, which returns `1`).
4. **Challenge:** Write a recursive function `is_palindrome(word)` that returns `True` if a word reads the same forwards and backwards (e.g. `"level"`), and `False` otherwise. Base case: a string of length 0 or 1 is always a palindrome. Recursive case: check if the first and last letters match, then recurse on the middle portion.

---
⬅️ Previous: [03 — Scope & Lambda Functions](03-scope-and-lambda.md) | ➡️ **Section Complete!** Next: [05 — Modules & Files](../05-modules-and-files/01-modules-and-imports.md)
