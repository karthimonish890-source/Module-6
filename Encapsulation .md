# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```
class Rectangle:
    def __init__(self, l, b):
        self.__length = l
        self.__breadth = b

    def display(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)


l = int(input("Enter length: "))
b = int(input("Enter breadth: "))

obj = Rectangle(l, b)
obj.display()
```
## Output
<img width="182" height="82" alt="Screenshot 2026-12-18 224636" src="https://github.com/user-attachments/assets/a016c0ac-3597-4bf6-af9e-9e44d11dfdcf" />

## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
