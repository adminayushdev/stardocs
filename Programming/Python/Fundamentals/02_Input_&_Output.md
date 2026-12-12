# Input and Output in Python

## 1. Introduction to Input and Output

Input and Output (I/O) are fundamental concepts in Python programming.

- **Input:** The process of receiving data from the user.
- **Output:** The process of displaying information to the user.

Python provides two important built-in functions for basic input and output operations:

1. `input()` – Used to take input from the user.
2. `print()` – Used to display output on the screen.

## 2. Output in Python – `print()`

### Definition

The `print()` function is a built-in Python function used to display text, variables, values, and expressions on the screen.

### Syntax

```python
print(object, sep=' ', end='\n')
```

### Example: Print Your Name with Age

```python
print("Ayush Gupta", 21)
```

**Console Output:**

```text
Ayush Gupta 21
```

## 3. Important Parameters of `print()`

### A. `sep` Parameter

- `sep` stands for separator.
- It specifies the separator between multiple values.
- Its default value is a single space (`' '`).

**Example:**

```python
print("Python", "Java", "C++", sep="-")
```

**Console Output:**

```text
Python-Java-C++
```

### B. `end` Parameter

- `end` specifies what is printed at the end of a print statement.
- Its default value is a newline (`'\n'`).
- It can be changed to print multiple outputs on the same line.

**Example:**

```python
print("Hello", end="_")
print("World")
```

**Console Output:**

```text
Hello_World
```

### C. `file` Parameter

- It specifies where the output should be written.
- By default, output is displayed on the standard output stream, usually the screen.

### D. `flush` Parameter

- It determines whether the output buffer should be flushed immediately.
- Its default value is `False`.

## 4. Input in Python – `input()`

### Definition

The `input()` function is a built-in Python function used to accept data from the user through the keyboard.

### Syntax

```python
variable = input("Message")
```

### Example: Taking String Input

```python
name = input("Enter your name: ")
print("Your name is", name)
```

**Console Output:**

```text
Enter your name: Rahul
Your name is Rahul
```

**Explanation:**

- `input()` displays a message and waits for the user.
- The entered value is stored in the variable `name`.
- By default, `input()` returns data as a string.

## 5. Type Conversion with `input()`

The `input()` function always returns a string. To accept numeric values, we need type conversion.

### A. Integer Input

Use `int()` to convert input into an integer.

```python
age = int(input("Enter your age: "))
print(age)
```

### B. Float Input

Use `float()` to convert input into a decimal number.

```python
price = float(input("Enter price: "))
print(price)
```

### C. String Input

Use `str()` to convert a value into a string.

```python
number = str(100)
print(number)
```

## 6. Taking Multiple Inputs

Python allows us to accept multiple values in a single input statement.

### A. Using `split()`

```python
a, b = input("Enter two numbers: ").split()

print(a)
print(b)
```

**Input:**

```text
10 20
```

**Console Output:**

```text
10
20
```

### B. Using `map()` and `int()`

```python
a, b = map(int, input("Enter two numbers: ").split())

print(a + b)
```

**Input:**

```text
10 20
```

**Console Output:**

```text
30
```

**Explanation:**

- `input()` accepts user input.
- `split()` separates the entered values.
- `map()` applies `int()` to each value.
- The converted values are stored in `a` and `b`.

## 7. Formatted Output in Python

Formatted output means displaying data in a specific and readable format.

Python provides three common methods for formatting output.

### A. Using f-strings

- Introduced in Python 3.6.
- Also called formatted string literals.
- Use `f` before the opening quotation mark.
- Variables are placed inside `{}`.

**Example:**

```python
name = "Rahul"
age = 20

print(f"My name is {name} and my age is {age}")
```

**Console Output:**

```text
My name is Rahul and my age is 20
```

### B. Using `format()` Method

The `format()` method inserts values into placeholders `{}`.

**Example:**

```python
name = "Rahul"
age = 20

print("My name is {} and my age is {}".format(name, age))
```

**Console Output:**

```text
My name is Rahul and my age is 20
```

### C. Using `%` Formatting

Python also supports the older style of string formatting using `%` operators.

| Format Specifier | Meaning |
|---|---|
| `%s` | String |
| `%d` | Integer |
| `%f` | Float |
| `%.2f` | Float up to 2 decimal places |

**Example:**

```python
name = "Rahul"
age = 20

print("Name: %s, Age: %d" % (name, age))
```

**Console Output:**

```text
Name: Rahul, Age: 20
```

## 8. Practical Examples of Input and Output

### Example 1: Addition of Two Numbers

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

sum = a + b

print("Addition =", sum)
```

**Console Output:**

```text
Enter first number: 11
Enter second number: 28
Addition = 39
```

### Example 2: Calculate Area of Rectangle

```python
length = float(input("Enter length: "))
breadth = float(input("Enter breadth: "))

area = length * breadth

print("Area =", area)
```
**Console Output:**

```text
Enter length: 20
Enter breadth: 30
Area = 600.0
```

### Example 3: Display Student Details

```python
name = input("Enter name: ")
roll = int(input("Enter roll number: "))
marks = float(input("Enter marks: "))

print("\nStudent Details")
print("Name:", name)
print("Roll Number:", roll)
print("Marks:", marks)
```
**Console Output:**

```text
Enter name: Shubhi
Enter roll number: 51
Enter marks: 98

Student Details
Name: Shubhi
Roll Number: 51
Marks: 98.0
```

## 9. Difference Between `input()` and `print()`

| `input()` | `print()` |
|---|---|
| Takes data from the user. | Displays data to the user. |
| Used for input operations. | Used for output operations. |
| Returns input as a string. | Returns `None`. |
| Accepts an optional prompt. | Accepts multiple objects. |

## 10. Important Points to Remember

1. `input()` always returns a string.
2. `int()` converts compatible values into integers.
3. `float()` converts compatible values into floating-point numbers.
4. `print()` displays output on the screen by default.
5. `sep` controls the separator between printed values.
6. `end` controls what is printed at the end.
7. f-strings provide a convenient way to format output.
8. Invalid numeric input can raise a `ValueError`.

## 11. Practice Questions

1. Write a program to accept your name and display it.
2. Write a program to add two numbers entered by the user.
3. Write a program to calculate the area of a circle.
4. Write a program to accept three numbers and calculate their average.
5. Write a program to accept a student's name, roll number, and marks.
6. Demonstrate the use of `sep` and `end`.
7. Print student details using an f-string.
8. Take two integers in a single input statement and display their product.

## 12. Quick Revision

| Function / Method | Purpose |
|---|---|
| `print()` | Display output |
| `input()` | Accept user input |
| `int()` | Convert to integer |
| `float()` | Convert to float |
| `str()` | Convert to string |
| `split()` | Split a string into parts |
| `map()` | Apply a function to multiple elements |
| `format()` | Format strings |

---
