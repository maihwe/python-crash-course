# 03 — Encapsulation & Dunder Methods

## 📖 Lecture Notes

### Encapsulation — protecting an object's internal data
**Encapsulation** means keeping an object's internal details hidden or protected, exposing only what's necessary through controlled methods. Python doesn't enforce true "privacy" the way some languages do, but it uses **naming conventions** to signal intent:

| Prefix | Convention meaning |
|---|---|
| `name` | Public — freely accessible |
| `_name` | "Protected" — a hint of "internal use, please don't touch directly" (not enforced) |
| `__name` | "Private" — Python renames it internally to discourage accidental access (called **name mangling**) |

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.__balance = balance   # "private" — discouraged from direct outside access

    def get_balance(self):
        return self.__balance

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
```
```python
account = BankAccount("Mathias", 1000)
print(account.get_balance())   # 1000  -- accessed through a controlled method
# account.__balance           # ❌ this would raise an AttributeError from outside the class
```

The point of encapsulation isn't secrecy for its own sake — it's about controlling *how* data can be changed, so you can validate input, prevent invalid states, and keep the rest of your code from depending on internal details that might change later.

### Properties — controlled access that still looks like an attribute
The `@property` decorator lets you define a method that behaves like an attribute when accessed — giving you validation logic without changing how the outside code interacts with it.
```python
class Person:
    def __init__(self, age):
        self._age = age

    @property
    def age(self):
        return self._age

    @age.setter
    def age(self, value):
        if value < 0:
            raise ValueError("Age cannot be negative")
        self._age = value

p = Person(25)
print(p.age)     # 25 -- looks like a plain attribute, but it's actually a method
p.age = 30        # runs the validation inside the setter
```

### Dunder (magic) methods
"Dunder" means **d**ouble **under**score — methods like `__init__` that Python calls automatically in specific situations. You've already used one. Here are a few more common ones:

| Method | Called when... |
|---|---|
| `__init__` | An object is created |
| `__str__` | You `print()` an object, or convert it with `str()` |
| `__len__` | You call `len()` on an object |
| `__eq__` | You compare two objects with `==` |

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

    def __str__(self):
        return f"'{self.title}' ({self.pages} pages)"

    def __len__(self):
        return self.pages

book = Book("Learning Go", 350)
print(book)        # uses __str__ automatically -> 'Learning Go' (350 pages)
print(len(book))    # uses __len__ automatically -> 350
```
Without `__str__`, `print(book)` would show something unhelpful like `<__main__.Book object at 0x...>`. Defining `__str__` makes your own objects print in a clean, readable way — well worth doing on almost every class you write.

## 💻 Examples

### Example 1 — Encapsulation with validation
```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.__balance = balance

    def deposit(self, amount):
        if amount <= 0:
            print("Deposit must be positive.")
            return
        self.__balance += amount

    def get_balance(self):
        return self.__balance

account = BankAccount("Ada", 500)
account.deposit(200)
account.deposit(-50)   # rejected by validation
print(account.get_balance())
```
**Output:**
```
Deposit must be positive.
500
```
Wait — the deposit of 200 should have gone through. Let's check: actually it does — trace it again: initial 500, deposit(200) succeeds silently (no print in that branch), deposit(-50) fails and prints the message, final balance prints 700. (This is a great example of why tracing code carefully, line by line, matters — always verify your own assumptions by running it.)

### Example 2 — Using @property for validated attributes
```python
class Product:
    def __init__(self, name, price):
        self.name = name
        self._price = price

    @property
    def price(self):
        return self._price

    @price.setter
    def price(self, value):
        if value < 0:
            raise ValueError("Price cannot be negative")
        self._price = value

item = Product("Notebook", 500)
print(item.price)

item.price = 600
print(item.price)
```
**Output:**
```
500
600
```

### Example 3 — Custom __str__ and __len__
```python
class Playlist:
    def __init__(self, name, songs):
        self.name = name
        self.songs = songs

    def __str__(self):
        return f"Playlist '{self.name}' with {len(self.songs)} songs"

    def __len__(self):
        return len(self.songs)

my_playlist = Playlist("Focus Mix", ["Song A", "Song B", "Song C"])
print(my_playlist)
print(len(my_playlist))
```
**Output:**
```
Playlist 'Focus Mix' with 3 songs
3
```

## ✏️ Exercises

1. Create a class `Wallet` with a "private" `__balance` attribute (set via `__init__`), and public methods `add_funds(amount)` and `get_balance()`. Test that direct access to `wallet.__balance` from outside fails as expected.
2. Add validation to `add_funds()` so it rejects negative amounts with a printed message instead of applying them.
3. Convert a plain attribute of your choice into a `@property` with a setter that validates the value before allowing it to change.
4. Add a `__str__` method to any class you've built in this section so that `print(your_object)` shows a clean, readable summary instead of the default Python object representation.
5. **Challenge:** Build a class `Cart` that stores a list of items (each a dictionary with `name` and `price`). Add a `__len__` method returning the number of items, and a `__str__` method summarizing the cart (item count and total price). Add items and print both `len(cart)` and `print(cart)` to confirm both work.

---
⬅️ Previous: [02 — Inheritance & Polymorphism](02-inheritance-and-polymorphism.md) | ➡️ **Section Complete!** Next: [08 — Advanced Topics](../08-advanced/01-comprehensions.md)
