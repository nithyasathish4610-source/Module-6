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
