# 01 — Hello, World!

## 📖 Lecture Notes

Every programmer's very first program is the same: make the computer say "Hello, World!" It's a tradition — and a good one, because it proves your setup works before you build anything more complex.

In Python, this takes exactly **one line**. That's part of why Python is such a popular first language: it removes the ceremony and lets you focus on ideas.

A Python program is just a plain text file, saved with a `.py` extension, that Python reads from top to bottom and executes line by line.

To run it:
```bash
python3 hello.py
```

That's the whole workflow you'll use for every program in this curriculum: **write code in a `.py` file → run it from the terminal → read the output.**

## 💻 Examples

### Example 1 — The classic
```python
print("Hello, World!")
```
**Output:**
```
Hello, World!
```

`print()` is a built-in function that displays whatever you put inside the parentheses onto the screen. We'll dig deeper into `print()` in Lesson 4 — for now, just know it's how Python "talks" to you.

### Example 2 — Personalizing it
```python
print("Hello, Mathias!")
print("Welcome to Python.")
```
**Output:**
```
Hello, Mathias!
Welcome to Python.
```

Notice: each `print()` call outputs on its own new line, automatically. You didn't have to tell it to move to the next line — Python does that for you by default.

### Example 3 — A tiny bit of personality
```python
print("=" * 20)
print("Hello, World!")
print("=" * 20)
```
**Output:**
```
====================
Hello, World!
====================
```

Yes — you can multiply a string by a number to repeat it. We'll explain exactly why that works in Lesson 6 (Strings). For now, just enjoy that Python lets you do fun little things like this on day one.

## ✏️ Exercises

1. Create a file called `hello.py` and make it print `Hello, World!` exactly as shown above. Run it.
2. Modify it to print your own name instead: `Hello, <Your Name>!`
3. Make it print three different lines: your name, your favorite programming language (even if it's the one you're learning now), and one goal you have for learning Python.
4. Use the `"=" * N` trick to print a box made of dashes (`-`) around a message of your choice.
5. **Challenge:** Without using three separate `print()` calls, print the following using a *single* `print()` call and `\n` (newline character) inside the string:
   ```
   Line one
   Line two
   Line three
   ```

---
⬅️ Previous: — | ➡️ Next: [02 — Variables](02-variables.md)
