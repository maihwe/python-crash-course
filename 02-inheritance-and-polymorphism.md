# 02 — Inheritance & Polymorphism

## 📖 Lecture Notes

### Inheritance — building a class from another class
**Inheritance** lets one class (the **child** or **subclass**) reuse and extend the attributes and methods of another class (the **parent** or **superclass**). This avoids duplicating code between classes that share common behavior.

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        print(f"{self.name} makes a sound")

class Dog(Animal):          # Dog inherits from Animal
    def speak(self):          # overrides the parent's method
        print(f"{self.name} says Woof!")

class Cat(Animal):
    def speak(self):
        print(f"{self.name} says Meow!")
```
```python
dog = Dog("Rex")
cat = Cat("Whiskers")

dog.speak()   # Rex says Woof!
cat.speak()   # Whiskers says Meow!
```
`Dog(Animal)` means "`Dog` inherits from `Animal`." Both `Dog` and `Cat` automatically get `__init__` and any other method from `Animal`, unless they define their own version (which **overrides** the parent's).

### Using `super()` to call the parent's version
Sometimes a child class wants to *extend* the parent's behavior rather than fully replace it. `super()` lets you call the parent class's method from inside the child's.
```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

class Manager(Employee):
    def __init__(self, name, salary, team_size):
        super().__init__(name, salary)   # runs Employee's __init__ first
        self.team_size = team_size         # then adds Manager-specific data

m = Manager("Ada", 5000, 6)
print(m.name, m.salary, m.team_size)
```
**Output:**
```
Ada 5000 6
```

### Polymorphism — same method name, different behavior
**Polymorphism** means different classes can define a method with the same name, and you can call that method on any of them without knowing exactly which class you're dealing with — each object responds in its own way.
```python
animals = [Dog("Rex"), Cat("Whiskers"), Dog("Max")]

for animal in animals:
    animal.speak()   # Python calls the correct version automatically
```
**Output:**
```
Rex says Woof!
Whiskers says Meow!
Max says Woof!
```
This is powerful: you can write code that works with *any* `Animal` subclass, without needing to know in advance whether it's a `Dog`, `Cat`, or something else entirely.

## 💻 Examples

### Example 1 — Basic inheritance and method override
```python
class Shape:
    def area(self):
        return 0

class Square(Shape):
    def __init__(self, side):
        self.side = side

    def area(self):
        return self.side ** 2

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14159 * self.radius ** 2

shapes = [Square(4), Circle(3)]

for shape in shapes:
    print(f"{type(shape).__name__} area: {shape.area():.2f}")
```
**Output:**
```
Square area: 16.00
Circle area: 28.27
```

### Example 2 — Using super() to extend behavior
```python
class Vehicle:
    def __init__(self, brand):
        self.brand = brand

    def describe(self):
        return f"A vehicle made by {self.brand}"

class ElectricCar(Vehicle):
    def __init__(self, brand, battery_range):
        super().__init__(brand)
        self.battery_range = battery_range

    def describe(self):
        base_description = super().describe()
        return f"{base_description}, with a range of {self.battery_range}km"

car = ElectricCar("Tesla", 400)
print(car.describe())
```
**Output:**
```
A vehicle made by Tesla, with a range of 400km
```

### Example 3 — Polymorphism in a loop
```python
class Staff:
    def __init__(self, name):
        self.name = name

    def role(self):
        return "General Staff"

class Teacher(Staff):
    def role(self):
        return "Teacher"

class Mentor(Staff):
    def role(self):
        return "Mentor"

people = [Teacher("Ada"), Mentor("Mathias"), Staff("Bola")]

for person in people:
    print(f"{person.name}: {person.role()}")
```
**Output:**
```
Ada: Teacher
Mathias: Mentor
Bola: General Staff
```

## ✏️ Exercises

1. Create a parent class `Person` with `name` and `age` attributes and a method `introduce()`. Create a child class `Student` that inherits from `Person` and adds a `course` attribute, overriding `introduce()` to also mention the course.
2. Using `super()`, make `Student`'s `__init__` call `Person`'s `__init__` for `name` and `age`, before adding `course` itself.
3. Create three shape classes (`Triangle`, `Square`, `Circle`) that all inherit from a `Shape` base class with an `area()` method each overrides. Put instances of all three in a list and loop through printing each area.
4. Explain, in a comment, the difference between **inheritance** and **polymorphism** in your own words, using the classes you just built as your example.
5. **Challenge:** Build a small `Employee` hierarchy: a base `Employee` class with `name` and a method `calculate_pay()` returning a fixed base pay. Create two subclasses, `Manager` (adds a bonus on top of base pay) and `Intern` (returns a reduced stipend instead), each overriding `calculate_pay()` appropriately. Loop through a list containing all three types and print each person's pay.

---
⬅️ Previous: [01 — Classes & Objects](01-classes-and-objects.md) | ➡️ Next: [03 — Encapsulation & Dunder Methods](03-encapsulation-and-dunder-methods.md)
