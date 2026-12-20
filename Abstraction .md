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
        l = 10
        b = 5
        print("Area of Rectangle:", l * b)

class Circle(Shape):
    def calculate_area(self):
        r = 5
        print("Area of Circle:", 3.14 * r * r)

r = Rectangle()
r.calculate_area()

c = Circle()
c.calculate_area()
## Output
Area of Rectangle: 50
Area of Circle: 78.5
## Result
## **Ex: Python OOP – Abstract Class & Method Example**

### **Aim**

To create an abstract class named `Shape` with an abstract method `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

### **Program**

```
from abc import ABC, abstractmethodclass Shape(ABC):    @abstractmethod    def calculate_area(self):        passclass Rectangle(Shape):    def calculate_area(self):        l = 10        b = 5        print("Area of Rectangle:", l * b)class Circle(Shape):    def calculate_area(self):        r = 5        print("Area of Circle:", 3.14 * r * r)r = Rectangle()r.calculate_area()c = Circle()c.calculate_area()
```

### **Output**

```
Area of Rectangle: 50
Area of Circle: 78.5
```

### **Result**

Thus, the Python program to demonstrate an abstract class and abstract method using Rectangle and Circle subclasses was executed successfully, and the expected output was obtained.
