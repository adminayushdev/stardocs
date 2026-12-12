# Checking Data Types in Python

## 1. Introduction

In Python, every value has a data type. Checking data types helps us understand what kind of data a variable stores.

Python provides the built-in `type()` function to check the data type of a value or variable.

## 2. Using the `type()` Function

### Syntax

```python
type(variable)
```

### Example

```python
name = "Python"
age = 20
price = 99.5
is_active = True

print(type(name))
print(type(age))
print(type(price))
print(type(is_active))
```

**Output:**

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

## 3. Checking Different Data Types

| Data Type | Example | Output |
|---|---|---|
| Integer (`int`) | `10` | `<class 'int'>` |
| Float (`float`) | `10.5` | `<class 'float'>` |
| String (`str`) | `"Hello"` | `<class 'str'>` |
| Boolean (`bool`) | `True` | `<class 'bool'>` |
| List (`list`) | `[1, 2, 3]` | `<class 'list'>` |
| Tuple (`tuple`) | `(1, 2, 3)` | `<class 'tuple'>` |
| Set (`set`) | `{1, 2, 3}` | `<class 'set'>` |
| Dictionary (`dict`) | `{"a": 1}` | `<class 'dict'>` |

## 4. Using the `isinstance()` Function

The `isinstance()` function checks whether a value belongs to a particular data type.

### Syntax

```python
isinstance(value, data_type)
```

### Example

```python
age = 25

print(isinstance(age, int))
print(isinstance(age, str))
```

**Output:**

```text
True
False
```

## 5. Difference Between `type()` and `isinstance()`

| `type()` | `isinstance()` |
|---|---|
| Returns the exact type of an object. | Checks whether an object belongs to a specified type or its subclass. |
| Used to identify data types. | Used to validate data types. |
| Returns a type object. | Returns `True` or `False`. |

## 6. Practical Example

```python
number = 100

if isinstance(number, int):
    print("The variable contains an integer.")
else:
    print("The variable does not contain an integer.")
```

**Output:**

```text
The variable contains an integer.
```

## 7. Key Points to Remember

- Python provides the `type()` function to identify data types.
- The `isinstance()` function checks whether a value belongs to a specific type.
- Python is a dynamically typed language.
- A variable's data type depends on the value assigned to it.
- Data type checking is useful for debugging and input validation.

## 8. Practice Questions

1. What is the purpose of the `type()` function?
2. What is the difference between `type()` and `isinstance()`?
3. Find the data types of `10`, `10.5`, `"Python"`, and `True`.
4. Write a program to check whether a variable contains a string.
5. Write a program to check whether a number is an integer.