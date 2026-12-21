# Python Variables

## 1. What Are Variables?

A **variable** in Python is a name used to store or reference a value in memory.

Variables allow us to store data and use it later in our programs.

### Example

```python
name = "John"
age = 20
price = 99.99
```

Here:
- `name` stores the string `"John"`.
- `age` stores the integer `20`.
- `price` stores the float `99.99`.

## 2. How to Create Variables

In Python, variables are created when you assign a value to them.

### Syntax

```python
variable_name = value
```

### Example

```python
x = 10
y = 20

print(x)
print(y)
```

**Console Output:**
```text
10
20
```

## 3. Rules for Naming Variables

Python has some rules for naming variables:

1. Variable names must start with a letter or underscore (`_`).
2. Variable names cannot start with a number.
3. Variable names can contain letters, numbers, and underscores.
4. Variable names are case-sensitive.
5. Spaces are not allowed in variable names.
6. Python keywords cannot be used as variable names.

### Valid Variable Names

```python
name = "Alex"
age = 25
_user = "John"
student_name = "David"
number1 = 100
```

### Invalid Variable Names

```python
1name = "Alex"       # Cannot start with a number
student name = "Sam" # Spaces are not allowed
class = "Python"     # Reserved keyword
```

## 4. Types of Variables

Python variables can store different types of data.

| Data Type | Example |
|---|---|
| Integer (`int`) | `age = 20` |
| Float (`float`) | `price = 99.5` |
| String (`str`) | `name = "John"` |
| Boolean (`bool`) | `is_active = True` |
| List (`list`) | `numbers = [1, 2, 3]` |
| Tuple (`tuple`) | `colors = ("red", "blue")` |
| Dictionary (`dict`) | `student = {"name": "John"}` |
| Set (`set`) | `values = {1, 2, 3}` |

## 5. Checking Variable Data Types

Python provides the `type()` function to check the data type of a variable.

### Example

```python
name = "John"
age = 20
price = 99.5

print(type(name))
print(type(age))
print(type(price))
```

**Console Output:**
```text
<class 'str'>
<class 'int'>
<class 'float'>
```

## 6. Assigning Multiple Variables

Python allows us to assign values to multiple variables in different ways.

### Multiple Assignment

```python
a, b, c = 10, 20, 30

print(a)
print(b)
print(c)
```

### Assigning the Same Value

```python
x = y = z = 100

print(x, y, z)
```

## 7. Changing Variable Values

You can change the value of a variable whenever needed.

### Example

```python
x = 10
print(x)

x = 50
print(x)
```

**Console Output:**
```text
10
50
```

## 8. Dynamic Typing in Python

Python is a dynamically typed language.

This means you do not need to declare a variable's data type explicitly. Python determines the type automatically.

### Example

```python
x = 10
print(type(x))

x = "Hello"
print(type(x))
```

**Console Output:**
```text
<class 'int'>
<class 'str'>
```

## 9. Variable Naming Best Practices

Follow these practices to write clean and readable Python code:

- Use meaningful variable names.
- Use lowercase letters for variable names.
- Use underscores to separate words.
- Avoid single-letter names unless appropriate.
- Use descriptive names instead of unclear abbreviations.

### Good Examples

```python
student_name = "Alex"
total_marks = 450
employee_salary = 50000
```

### Bad Examples

```python
x = "Alex"
tm = 450
es = 50000
```

## 10. Important Points to Remember

- Variables are used to store or reference data.
- Python variables do not require explicit type declarations.
- Variables are created through assignment.
- Python is dynamically typed.
- Variable names are case-sensitive.
- The `type()` function checks the data type.
- A variable's value and data type can change.

## 11. Practice Questions

1. Create variables for a student's name, age, and marks.
2. Print the data type of an integer, float, and string.
3. Assign values to three variables in one statement.
4. Assign the same value to three variables.
5. Identify the invalid names: `2name`, `first_name`, `class`, `user-age`.
6. Explain dynamic typing with an example.

## 12. Quick Revision

| Concept | Summary |
|---|---|
| Assignment | `name = "Ayush"` |
| Type checking | `type(value)` |
| Multiple assignment | `a, b = 10, 20` |
| Same-value assignment | `x = y = 0` |
| Naming style | `snake_case` |
| Dynamic typing | A name can be assigned values of different types |
