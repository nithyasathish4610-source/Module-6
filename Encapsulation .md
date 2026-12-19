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
class Rectangle:
    def __init__(self):
        self.__length = 10
        self.__breadth = 5

        print("Length:", self.__length)
        print("Breadth:", self.__breadth)

obj = Rectangle()
## Output
<img width="622" height="192" alt="image" src="https://github.com/user-attachments/assets/f1ab2c1e-9483-4b9b-898f-cf12694dbdd7" />

## Result
The Python program was executed successfully. Encapsulation was implemented using private variables __length and __breadth in the Rectangle class. The private variables were initialized using the constructor and displayed from within the class.
