# 04 — The `print()` Function

## 📖 Lecture Notes

You've already used `print()` a few times — now let's understand it properly.

`print()` is a **built-in function**: a ready-made tool Python provides so you don't have to build everything from scratch. Its job is to display output to the screen (technically, to "standard output").

### Basic syntax
```python
print(value1, value2, value3, ...)
```
You can pass it one value, or several separated by commas — `print()` will display them all, separated by a space by default.

### Useful `print()` keyword arguments

- `sep=` — controls what goes *between* multiple values (default is a space `" "`).
- `end=` — controls what goes *after* the print statement (default is a newline `"\n"`).

```python
print("a", "b", "c", sep="-")     # a-b-c
print("Hello", end=" ")
print("World")                     # Hello World  (on the same line!)
```

### Escape characters
Inside strings, a backslash `\` starts an **escape sequence** — a way to insert special characters:

| Sequence | Meaning |
|---|---|
| `\n` | New line |
| `\t` | Tab space |
| `\\` | A literal backslash |
| `\"` | A literal double quote (inside a `"..."` string) |

## 💻 Examples

### Example 1 — Multiple values in one print
```python
name = "Mathias"
age = 25
print("Name:", name, "Age:", age)
```
**Output:**
```
Name: Mathias Age: 25
```

### Example 2 — Custom separator and ending
```python
print("apple", "banana", "cherry", sep=", ")
print("Loading", end="...")
print("Done!")
```
**Output:**
```
apple, banana, cherry
Loading...Done!
```

### Example 3 — Escape sequences
```python
print("Line one\nLine two")
print("Name:\tMathias")
print("She said, \"Python is fun.\"")
```
**Output:**
```
Line one
Line two
Name:	Mathias
She said, "Python is fun."
```

## ✏️ Exercises

1. Print three fruits (`"apple"`, `"banana"`, `"cherry"`) with a comma-and-space between them, on one line, using `sep`.
2. Use `end=""` to print the numbers 1 to 5 all on the same line, separated by a space, without using a loop yet (just five separate `print()` calls).
3. Print a small "receipt" using `\n` and `\t` to format it like:
   ```
   Receipt
   	Item: Coffee
   	Price: $3
   ```
4. **Challenge:** Using a single `print()` statement, output the following exactly (including the quotes):
   ```
   He said, "Python is easy!"
   ```

---
⬅️ Previous: [03 — Data Types](03-data-types.md) | ➡️ Next: [05 — Input & Output](05-input-and-output.md)
