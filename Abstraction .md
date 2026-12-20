# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
from abc import ABC, abstractmethod
import math

class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):
    def __init__(self, length=5, breadth=3):
        self.length = length
        self.breadth = breadth
    def calculate_area(self):
        return self.length * self.breadth

class Circle(Shape):
    def __init__(self, radius=4):
        self.radius = radius
    def calculate_area(self):
        return math.pi * self.radius * self.radius

r = Rectangle()
c = Circle()
print("Rectangle Area:", r.calculate_area())
print("Circle Area:", c.calculate_area())

## Output
<img width="1242" height="616" alt="WhatsApp Image 2026-12-20 at 6 04 21 PM" src="https://github.com/user-attachments/assets/3cb98e6f-d3d7-41dc-8d19-8814c23e9aad" />
<img width="1221" height="606" alt="WhatsApp Image 2026-12-20 at 6 05 54 PM" src="https://github.com/user-attachments/assets/66031fe4-df52-4d34-9ba9-52f0c8269791" />

## Result
The program executed successfully and produced the required output.
