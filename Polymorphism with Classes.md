# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program

class Beans:
    def type(self):
        print("Type: Vegetable")

    def color(self):
        print("Color: Green")

class Mango:
    def type(self):
        print("Type: Fruit")

    def color(self):
        print("Color: Yellow")

def display(obj):
    obj.type()
    obj.color()

b = Beans()
m = Mango()

display(b)
display(m)

## Output
Type: Vegetable
Color: Green
Type: Fruit
Color: Yellow
## Result
## **Ex: Python OOP – Polymorphism with Classes**

### **Aim**

To create two classes, `Beans` and `Mango`, and a generic function that accepts any object and displays its type (Fruit or Vegetable) and color using polymorphism.

### **Program**

```
class Beans:    def type(self):        print("Type: Vegetable")    def color(self):        print("Color: Green")class Mango:    def type(self):        print("Type: Fruit")    def color(self):        print("Color: Yellow")def display(obj):    obj.type()    obj.color()b = Beans()m = Mango()display(b)display(m)
```

### **Output**

```
Type: Vegetable
Color: Green
Type: Fruit
Color: Yellow
```

### **Result**

Thus, the Python program to demonstrate polymorphism using Beans and Mango classes was executed successfully, and the expected output was obtained.
