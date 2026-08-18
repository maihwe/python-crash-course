# 01 — Classes & Objects

## 📖 Lecture Notes

**Object-Oriented Programming (OOP)** organizes code around **objects** — bundles of data (attributes) and behavior (methods) modeled after real-world things. A **class** is the blueprint; an **object** (or **instance**) is a specific thing built from that blueprint.

> If you've worked with Go structs and methods before, this will feel familiar: a Python class is roughly Go's `struct` + its associated methods, combined into one definition.

### Defining a class
```python
class Dog:
    def __init__(self, name, breed):
        self.name = name      # attribute
        self.breed = breed    # attribute

    def bark(self):           # method
        print(f"{self.name} says Woof!")
```

- `__init__` is the **constructor** — it runs automatically when you create a new object, and sets up its initial attributes.
- `self` refers to *this specific object* — it's how a method accesses its own attributes. It must be the first parameter of every method, though you never pass it manually; Python supplies it automatically.

### Creating objects (instances)
```python
my_dog = Dog("Rex", "Labrador")
your_dog = Dog("Bella", "Poodle")

my_dog.bark()      # Rex says Woof!
your_dog.bark()    # Bella says Woof!
```
Each object has its **own** copy of the attributes — `my_dog.name` and `your_dog.name` are completely independent.

### Attributes vs. methods
- **Attributes** are the data stored on an object (`self.name`, `self.breed`).
- **Methods** are functions defined inside a class that operate on that object's data (`bark()`).

### Class attributes vs. instance attributes
An attribute defined directly inside the class (not inside `__init__`, not attached to `self`) is shared by **all** instances:
```python
class Dog:
    species = "Canis familiaris"   # class attribute — same for every dog

    def __init__(self, name):
        self.name = name             # instance attribute — unique per dog
```

## 💻 Examples

### Example 1 — A basic class with a constructor and method
```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def show_result(self):
        print(f"{self.name} scored {self.score}")

s1 = Student("Ada", 92)
s2 = Student("Chidi", 78)

s1.show_result()
s2.show_result()
```
**Output:**
```
Ada scored 92
Chidi scored 78
```

### Example 2 — A method that modifies its own object's state
```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount
        print(f"Deposited {amount}. New balance: {self.balance}")

    def withdraw(self, amount):
        if amount > self.balance:
            print("Insufficient funds.")
        else:
            self.balance -= amount
            print(f"Withdrew {amount}. New balance: {self.balance}")

account = BankAccount("Mathias", 1000)
account.deposit(500)
account.withdraw(300)
```
**Output:**
```
Deposited 500. New balance: 1500
Withdrew 300. New balance: 1200
```

### Example 3 — Class attribute shared across instances
```python
class Employee:
    company = "Obi LGA Systems"   # shared by every employee

    def __init__(self, name):
        self.name = name

e1 = Employee("Ada")
e2 = Employee("Bola")

print(e1.company)   # Obi LGA Systems
print(e2.company)   # Obi LGA Systems
```

## ✏️ Exercises

1. Create a class `Car` with attributes `make`, `model`, and `year`, set in `__init__`. Create two `Car` objects and print a description of each.
2. Add a method `honk()` to the `Car` class that prints `"<make> <model> says Beep!"`. Call it on both objects.
3. Create a class `Rectangle` with `width` and `height` attributes, and a method `area()` that returns `width * height`. Create one instance and print its area.
4. Add a method `deposit_interest(rate)` to the `BankAccount` example above, which increases the balance by `balance * rate`. Test it with a rate of `0.05` (5%).
5. **Challenge:** Build a class `Library` with a class attribute `books = []` shared across all instances, and an instance method `add_book(title)` that appends a title to that list. Reflect (as a comment) on what you observe when you create two different `Library` objects and add a book to each — do they share the same list? Why might that be surprising, and how does it connect to what you learned about class vs. instance attributes?

---
⬅️ Previous: [Section 6 — Error Handling](../06-error-handling/01-exceptions.md) | ➡️ Next: [02 — Inheritance & Polymorphism](02-inheritance-and-polymorphism.md)
