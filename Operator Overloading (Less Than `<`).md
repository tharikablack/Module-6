# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
class Number:
    def __init__(self, value):
        self.value = value

    def __lt__(self, other):
        return self.value < other.value

a = Number(10)
b = Number(20)

if a < b:
    print("10 is less than 20")
else:
    print("10 is not less than 20")
## Output
10 is less than 20
## Result
## **Ex: Python OOP – Operator Overloading (Less Than&#x20;**`<`**)**

### **Aim**

To write a Python program that demonstrates operator overloading by overloading the less than (`<`) operator using a custom class.

### **Program**

```
class Number:    def __init__(self, value):        self.value = value    def __lt__(self, other):        return self.value < other.valuea = Number(10)b = Number(20)if a < b:    print("10 is less than 20")else:    print("10 is not less than 20")
```

### **Output**

```
10 is less than 20
```

### **Result**

Thus, the Python program to demonstrate operator overloading using the less than (`<`) operator was executed successfully, and the expected output was obtained.
