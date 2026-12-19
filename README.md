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

class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):
    def calculate_area(self):
        length = 10
        breadth = 5
        print("Area of Rectangle:", length * breadth)

class Circle(Shape):
    def calculate_area(self):
        radius = 7
        print("Area of Circle:", 3.14 * radius * radius)

r = Rectangle()
c = Circle()

r.calculate_area()
c.calculate_area()
## Output
<img width="795" height="200" alt="image" src="https://github.com/user-attachments/assets/10884b7f-ef31-46e2-a089-1ad0e9b2da9a" />

## Result
The Python program was executed successfully. An abstract class Shape was created with an abstract method calculate_area(). The method was implemented in the Rectangle and Circle subclasses to calculate and display their respective areas.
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
