# OOPS AND SOLIDS

## Class & Object

**Class**: A class is a blueprint that defines the structure and behavior (data + methods) of objects.

**Object**: An object is an instance of a class created in memory.

```
class Student:
    def __init__(self, name, roll):
        self.name = name
        self.roll = roll

    def show(self):
        print("Name:", self.name)
        print("Roll:", self.roll)

s1 = Student("Jahnavi", 101)
s1.show()
```

---

## Encapsulation

**Encapsulation** is the process of bundling data and methods together while restricting direct access using private variables.

```
class Bank:
    def __init__(self, balance):
        self.__balance = balance   # private variable

    def deposit(self, amount):
        self.__balance += amount

    def get_balance(self):
        return self.__balance

b = Bank(1000)
b.deposit(500)
print(b.get_balance())
```

---

## Abstraction

**Abstraction** hides unnecessary implementation details and shows only the essential features.
```
from abc import ABC, abstractmethod

class Car(ABC):
    @abstractmethod
    def start(self):
        pass

class Tesla(Car):
    def start(self):
        print("Tesla starts silently")

t = Tesla()
t.start()
```

---

## Inheritance
**Inheritance** is an OOP concept where one class (child/subclass) acquires the properties and behaviors of another class (parent/superclass).

- **Single Inheritance**: A child class inherits from one parent class.
    ```
    class Parent:
        def show(self):
            print("Parent")

    class Child(Parent):
        def display(self):
            print("Child")

    c = Child()
    c.show()
    c.display()
    ```

- **Multiple Inheritance** A child class inherits from more than one parent class.
    ```
    class A:
        def showA(self):
            print("A")

    class B:
        def showB(self):
            print("B")

    class C(A, B):   # multiple inheritance
        pass

    c = C()
    c.showA()
    c.showB()
    ```

- **Multilevel Inheritance** Inheritance that forms a chain — child → parent → grandparent.
    ```
    class A:
        def showA(self):
            print("A")

    class B(A):
        def showB(self):
            print("B")

    class C(B):
        def showC(self):
            print("C")

    c = C()
    c.showA()
    c.showB()
    c.showC()
    ```

---

## Polymorphism
**Polymorphism** allows the same function name to behave differently based on the object calling it.
```
class Dog:
    def sound(self):
        print("Bark")

class Cat:
    def sound(self):
        print("Meow")

def make_sound(animal):
    animal.sound()

make_sound(Dog())
make_sound(Cat())
```

---

## Method Overloading and Method Overriding
**Method Overloading** Method overloading is defining multiple methods with the same name but different parameters (not natively in Python).
```
class Math:
    def add(self, a, b, c=0):
        return a + b + c

m = Math()
print(m.add(2, 3))
print(m.add(2, 3, 4))
```
```
class Parent:
    def show(self):
        print("Parent")

class Child(Parent):
    def show(self):
        print("Child")

c = Child()
c.show()
```

---
---
---

# SOLIDS

**SOLID**: SOLID is a set of five object-oriented design principles that help you write clean, maintainable, and easy-to-extend code. These five principles make software:
- Easier to understand
- Easier to change
- Less buggy
- More reusable

---

## Single Responsibility Principle (SRP):
A class should do only one job and have only one reason to change.
```
class Student:
    def save_to_db(self):
        pass
    def print_report(self):
        pass

- Good Code (Split responsibilities):
class StudentDB:
    def save(self):
        pass

class StudentReport:
    def print(self):
        pass
```

---

## Open/Closed Principle (OCP):
Classes should be open for extension but closed for modification.
```
class Discount:
    def get_discount(self, amount):
        return amount * 0.10

class PremiumDiscount(Discount):
    def get_discount(self, amount):
        return amount * 0.20    # extended behavior
```

---

## Liskov Substitution Principle (LSP):
A child class must be usable in place of its parent class without breaking anything.
```
class Bird:
    def fly(self):
        print("Bird flying")

class Sparrow(Bird):  # valid substitution
    pass

def make_it_fly(bird):
    bird.fly()

make_it_fly(Sparrow())   # Works perfectly
```

---

## Interface Segregation Principle (ISP):
Don’t force a class to implement methods it does not need.
```
class Worker:
    def code(self): pass
    def cook(self): pass

- Good Code (Split into small Interfaces):
class Coder:
    def code(self): pass

class Chef:
    def cook(self): pass
```

---

## Dependency Inversion Principle (DIP):
Depend on abstractions, not concrete classes.
```
class Database:
    def connect(self):
        pass

class MySQL(Database):
    def connect(self):
        pass

class App:
    def __init__(self, db: Database):
        self.db = db
```
