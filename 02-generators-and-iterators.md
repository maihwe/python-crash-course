# 02 — Generators & Iterators

## 📖 Lecture Notes

### Iterables and iterators
You've been using **iterables** since Section 2 — anything you can loop over with `for` (lists, strings, dictionaries, ranges) is an iterable. Under the hood, Python turns that iterable into an **iterator**: an object that produces one item at a time, remembering where it left off.

You rarely need to manage this manually, but it's worth seeing once:
```python
numbers = [1, 2, 3]
iterator = iter(numbers)

print(next(iterator))   # 1
print(next(iterator))   # 2
print(next(iterator))   # 3
print(next(iterator))   # raises StopIteration -- nothing left
```
A `for` loop is really just repeatedly calling `next()` behind the scenes, until it catches `StopIteration` and stops automatically.

### Generators — functions that produce values lazily
A **generator function** looks like a normal function, but uses `yield` instead of `return`. Each time it's asked for the next value, it runs until the `yield`, hands back that value, and **pauses** — remembering exactly where it stopped, ready to resume next time.

```python
def count_up_to(n):
    count = 1
    while count <= n:
        yield count
        count += 1

for number in count_up_to(5):
    print(number)
```
**Output:**
```
1
2
3
4
5
```

### Why use a generator instead of just building a list?
The key benefit is **memory efficiency**. A list holds every value in memory at once. A generator produces values **one at a time, on demand**, and never needs to store the whole sequence. This matters enormously when working with huge datasets, or sequences that are infinite or unknown in size — a normal list would run out of memory; a generator won't, because it only ever holds "the current value."

```python
# This would try to build a list of 100 million numbers all at once:
huge_list = [n for n in range(100_000_000)]

# This produces them one at a time, using almost no memory:
huge_generator = (n for n in range(100_000_000))
```
That second example — parentheses instead of square brackets — is called a **generator expression**, the generator equivalent of a list comprehension.

### Generators can only be consumed once
Unlike a list, once you've looped through a generator, it's exhausted — you can't loop through it again from the start without creating a new one.

## 💻 Examples

### Example 1 — A basic generator function
```python
def even_numbers(limit):
    n = 0
    while n <= limit:
        yield n
        n += 2

for even in even_numbers(10):
    print(even)
```
**Output:**
```
0
2
4
6
8
10
```

### Example 2 — Generator expression (memory-efficient alternative to a list comprehension)
```python
squares_gen = (n ** 2 for n in range(1, 6))

for square in squares_gen:
    print(square)
```
**Output:**
```
1
4
9
16
25
```

### Example 3 — A generator that never "runs out" until you stop asking
```python
def infinite_counter():
    n = 1
    while True:
        yield n
        n += 1

counter = infinite_counter()
print(next(counter))   # 1
print(next(counter))   # 2
print(next(counter))   # 3
# could keep calling next() forever — it never runs out on its own
```

## ✏️ Exercises

1. Write a generator function `countdown(n)` that yields numbers from `n` down to `1`. Loop through it and print each value.
2. Rewrite one of your earlier list comprehensions from Lesson 1 as a generator expression instead (parentheses instead of square brackets), and loop through it to print each value.
3. Write a generator function `multiples_of(x, count)` that yields the first `count` multiples of `x` (e.g. `multiples_of(3, 5)` yields `3, 6, 9, 12, 15`).
4. **Challenge:** Write a generator function `fibonacci_gen(count)` that yields the first `count` numbers of the Fibonacci sequence (0, 1, 1, 2, 3, 5, 8...), without pre-building a list — each value should be calculated and yielded one at a time as the loop asks for it.

---
⬅️ Previous: [01 — Comprehensions](01-comprehensions.md) | ➡️ Next: [03 — Decorators](03-decorators.md)
