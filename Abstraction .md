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
```
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):
    def calculate_area(self):
        l = int(input("Enter length: "))
        b = int(input("Enter breadth: "))
        print("Area of Rectangle:", l * b)

class Circle(Shape):
    def calculate_area(self):
        r = int(input("Enter radius: "))
        print("Area of Circle:", 3.14 * r * r)

r = Rectangle()
r.calculate_area()

c = Circle()
c.calculate_area()

```
## Output
<img width="262" height="100" alt="Screenshot 2026-12-18 224901" src="https://github.com/user-attachments/assets/2ee3bad0-e84e-4ab6-b869-1cbf5e6230c1" />


## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
