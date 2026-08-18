# 02 — Tuples & Sets

## 📖 Lecture Notes

Lists aren't the only collection type in Python. **Tuples** and **sets** solve different problems.

### Tuples — ordered, but immutable
A **tuple** looks like a list but uses parentheses, and once created, **cannot be changed** (no append, no removal, no reassigning individual items).

```python
point = (4, 7)
colors = ("red", "green", "blue")
```

Why use a tuple instead of a list? When you want to guarantee the data **won't accidentally change** — for example, GPS coordinates, or a fixed set of days in the week. Tuples are also slightly faster and can be used as dictionary keys (lists cannot — you'll see why this matters in Lesson 3).

```python
point[0] = 10   # ❌ TypeError — tuples don't support item assignment
```

You still index and slice tuples the same way as lists:
```python
point = (4, 7)
print(point[0])   # 4
```

**Unpacking** is a common, elegant use of tuples:
```python
x, y = point
print(x, y)   # 4 7
```

### Sets — unordered, no duplicates
A **set** is an unordered collection where every item is guaranteed to be **unique**. Adding a duplicate simply has no effect.

```python
unique_numbers = {1, 2, 3, 2, 1}
print(unique_numbers)   # {1, 2, 3}  -- duplicates automatically removed
```

Sets are extremely useful for:
- Removing duplicates from a list: `set(my_list)`
- Fast membership checks: `x in my_set` is faster than `x in my_list` for large collections
- Set math: union, intersection, difference

```python
a = {1, 2, 3}
b = {2, 3, 4}

print(a | b)   # union:        {1, 2, 3, 4}
print(a & b)   # intersection: {2, 3}
print(a - b)   # difference:   {1}
```

⚠️ Sets have **no guaranteed order**, and you cannot index into them (`my_set[0]` doesn't work) — if order or position matters, use a list.

## 💻 Examples

### Example 1 — Tuple for fixed data
```python
birthday = (2001, 6, 15)   # year, month, day
year, month, day = birthday
print(f"Born on {month}/{day}/{year}")
```
**Output:**
```
Born on 6/15/2001
```

### Example 2 — Removing duplicates with a set
```python
visitors = ["Ada", "Bola", "Ada", "Chidi", "Bola", "Ada"]
unique_visitors = set(visitors)

print(unique_visitors)
print(f"Unique visitor count: {len(unique_visitors)}")
```
**Output (order may vary):**
```
{'Ada', 'Bola', 'Chidi'}
Unique visitor count: 3
```

### Example 3 — Set operations for comparing groups
```python
python_students = {"Ada", "Bola", "Chidi"}
go_students = {"Bola", "David", "Chidi"}

both = python_students & go_students
only_python = python_students - go_students

print(f"Learning both: {both}")
print(f"Only Python: {only_python}")
```
**Output:**
```
Learning both: {'Bola', 'Chidi'}
Only Python: {'Ada'}
```

## ✏️ Exercises

1. Create a tuple `location = ("Ibadan", "Oyo State", "Nigeria")`. Unpack it into three variables and print a sentence using all three.
2. Try to change one value inside a tuple and observe the error Python gives you. Write, as a comment, what error type it is and why it happens.
3. Given a list with duplicate values, `data = [1, 2, 2, 3, 4, 4, 4, 5]`, convert it to a set to remove duplicates, then convert it back to a sorted list.
4. Given two sets of class attendees for two different days, find: who attended both days, who attended only day 1, and who attended only day 2.
5. **Challenge:** Write a function-free script that checks whether a list of numbers contains any duplicates at all, by comparing `len(my_list)` to `len(set(my_list))` — if they differ, duplicates exist. Test it on two different lists (one with duplicates, one without).

---
⬅️ Previous: [01 — Lists](01-lists.md) | ➡️ Next: [03 — Dictionaries](03-dictionaries.md)
