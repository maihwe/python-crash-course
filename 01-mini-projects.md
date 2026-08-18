# 01 — Mini Projects

## 📖 Overview

This is where everything comes together. Each project below combines multiple concepts from earlier sections — variables, control flow, functions, data structures, file handling, error handling, and OOP where relevant. Don't just read them — **build each one yourself**, from a blank file, before checking any hints.

Work through them in order — each one is slightly more involved than the last.

---

## Project 1: Command-Line Calculator

**What it should do:** Ask the user for two numbers and an operator (`+`, `-`, `*`, `/`), perform the calculation, and print the result. Keep running until the user types `"quit"`.

**Concepts used:** `input()`, `if`/`elif`, functions, `try`/`except` (for bad input and division by zero), `while True` loop with `break`.

**Suggested structure:**
```python
def calculate(a, operator, b):
    if operator == "+":
        return a + b
    elif operator == "-":
        return a - b
    elif operator == "*":
        return a * b
    elif operator == "/":
        return a / b
    else:
        raise ValueError("Unknown operator")

# Main loop:
# 1. Ask for first number, operator, second number (or "quit")
# 2. Wrap conversion + calculation in try/except
# 3. Print the result, or a friendly error message
# 4. Repeat
```

**Stretch goals:**
- Keep a history list of past calculations and let the user type `"history"` to view them.
- Support `**` (power) and `%` (modulo) as additional operators.

---

## Project 2: To-Do List App (with file persistence)

**What it should do:** Let the user add tasks, view all tasks, mark a task complete, and delete a task — saving everything to a JSON file so the list survives between runs.

**Concepts used:** Lists of dictionaries, functions, file handling, JSON, loops, `try`/`except` for a missing file on first run.

**Suggested structure:**
```python
import json

def load_tasks(filename="tasks.json"):
    try:
        with open(filename, "r") as file:
            return json.load(file)
    except FileNotFoundError:
        return []

def save_tasks(tasks, filename="tasks.json"):
    with open(filename, "w") as file:
        json.dump(tasks, file, indent=4)

def add_task(tasks, description):
    tasks.append({"description": description, "done": False})

def show_tasks(tasks):
    for i, task in enumerate(tasks):
        status = "✅" if task["done"] else "❌"
        print(f"{i}. {status} {task['description']}")

# Main loop: show a menu (add / view / complete / delete / quit),
# call the right function based on user choice, save after every change.
```

**Stretch goals:**
- Add due dates using the `datetime` module from Section 8.
- Add priority levels (`high`, `medium`, `low`) and sort tasks by priority when displaying.

---

## Project 3: Student Grade Manager (OOP version)

**What it should do:** Model students as objects, allow adding scores, calculating averages, and printing a class report — sorted from highest to lowest average.

**Concepts used:** Classes, `__init__`, methods, `__str__`, lists of objects, `sorted()` with a lambda key.

**Suggested structure:**
```python
class Student:
    def __init__(self, name):
        self.name = name
        self.scores = []

    def add_score(self, score):
        self.scores.append(score)

    def average(self):
        if not self.scores:
            return 0
        return sum(self.scores) / len(self.scores)

    def __str__(self):
        return f"{self.name}: {self.average():.1f} average"

# Create several Student objects, add scores, sort by average(),
# and print a ranked report.
```

**Stretch goals:**
- Add a `letter_grade()` method that converts the average into A/B/C/D/F.
- Save and load the whole class roster to/from a JSON file.

---

## ✏️ Exercises (beyond the three projects)

1. Pick **one** of the three projects above and build it fully, testing every feature by hand as you go.
2. Add proper error handling to your chosen project everywhere user input is involved — nothing should crash on bad input.
3. Refactor your chosen project to use at least one list comprehension and one f-string formatting trick from earlier sections.
4. **Challenge:** Combine ideas from Projects 2 and 3 — build a small "Student Records" system with file persistence (JSON), using classes for `Student` objects, that saves and reloads the full roster correctly between runs.

---
⬅️ Previous: [Section 8 — Advanced Topics](../08-advanced/04-regex-and-datetime.md) | ➡️ Next: [02 — Next Steps](02-next-steps.md)
