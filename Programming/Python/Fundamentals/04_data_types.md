# Python Data Types

## 1. Introduction

Data types define the type of value a variable can store in Python.

Python is a dynamically typed language, which means you do not need to explicitly declare the data type of a variable.

### Example

```python
name = "John"
age = 20
height = 5.8
is_student = True
```

Python automatically determines the data type of each variable.

---

## 2. Types of Data Types in Python

Python has several built-in data types, which can be divided into the following categories:

| Category | Data Types |
|---|---|
| Numeric | `int`, `float`, `complex` |
| Text | `str` |
| Boolean | `bool` |
| Sequence | `list`, `tuple`, `range` |
| Mapping | `dict` |
| Set | `set`, `frozenset` |
| Binary | `bytes`, `bytearray`, `memoryview` |
| None | `NoneType` |

---

## 3. Numeric Data Types

Numeric data types are used to store numerical values.

### 3.1 Integer (`int`)

- Stores whole numbers without decimal points.
- Can be positive, negative, or zero.

```python
age = 20
temperature = -5
number = 100

print(type(age))
# <class 'int'>
```

### 3.2 Float (`float`)

- Stores numbers with decimal points.
- Used for representing fractional values.

```python
price = 99.99
height = 5.8
temperature = -2.5

print(type(price))
# <class 'float'>
```

### 3.3 Complex (`complex`)

- Stores complex numbers.
- Contains a real part and an imaginary part.
- Uses `j` to represent the imaginary part.

```python
number = 3 + 5j

print(number)
print(type(number))
# <class 'complex'>
```

---

## 4. Text Data Type

### String (`str`)

- Used to store text.
- Strings are enclosed in single quotes, double quotes, or triple quotes.
- Strings are immutable, meaning their contents cannot be changed after creation.

```python
name = "Python"
message = 'Hello World'
description = """Python is easy to learn."""

print(type(name))
# <class 'str'>
```

---

## 5. Boolean Data Type

### Boolean (`bool`)

- Stores only two values: `True` and `False`.
- Commonly used in conditional statements and logical operations.

```python
is_active = True
is_logged_in = False

print(type(is_active))
# <class 'bool'>
```

---

## 6. Sequence Data Types

Sequence data types store multiple values in an ordered collection.

### 6.1 List (`list`)

- Stores multiple values in a single variable.
- Ordered and mutable.
- Allows duplicate values.
- Supports different data types.

```python
fruits = ["apple", "banana", "mango"]

fruits.append("orange")

print(fruits)
# ['apple', 'banana', 'mango', 'orange']
```

### 6.2 Tuple (`tuple`)

- Stores multiple values.
- Ordered and immutable.
- Allows duplicate values.
- Uses parentheses `()`.

```python
colors = ("red", "green", "blue")

print(colors)
print(type(colors))
# <class 'tuple'>
```

### 6.3 Range (`range`)

- Represents a sequence of integers.
- Commonly used in loops.
- Immutable.

```python
numbers = range(1, 6)

for number in numbers:
    print(number)

# Output:
# 1
# 2
# 3
# 4
# 5
```

---

## 7. Mapping Data Type

### Dictionary (`dict`)

- Stores data in key-value pairs.
- Mutable.
- Keys must be unique and hashable.
- Values can have different data types.

```python
student = {
    "name": "John",
    "age": 20,
    "course": "Python"
}

print(student["name"])
# John

print(type(student))
# <class 'dict'>
```

---

## 8. Set Data Types

### 8.1 Set (`set`)

- Stores unique values.
- Does not guarantee a particular iteration order.
- Mutable.
- Does not allow duplicate elements.

```python
numbers = {1, 2, 3, 4, 4}

print(numbers)
# {1, 2, 3, 4}
```

### 8.2 Frozen Set (`frozenset`)

- Similar to a set.
- Stores unique values.
- Immutable, meaning elements cannot be added or removed after creation.

```python
numbers = frozenset([1, 2, 3, 4])

print(numbers)
print(type(numbers))
# <class 'frozenset'>
```

---

## 9. Binary Data Types

Binary data types are used to work with binary data.

### 9.1 Bytes (`bytes`)

- Stores an immutable sequence of bytes.
- Each byte has a value between 0 and 255.

```python
data = b"Hello"

print(data)
print(type(data))
# <class 'bytes'>
```

### 9.2 Bytearray (`bytearray`)

- Similar to `bytes`.
- Stores a mutable sequence of bytes.

```python
data = bytearray([65, 66, 67])

data[0] = 68

print(data)
# bytearray(b'DBC')
```

### 9.3 Memoryview (`memoryview`)

- Provides access to the memory of binary objects.
- Helps work with binary data without copying it.

```python
data = memoryview(bytes([65, 66, 67]))

print(data[0])
# 65
```

---

## 10. None Data Type

### NoneType (`None`)

- Represents the absence of a value.
- Python uses `None` when a variable has no assigned meaningful value.
- `None` is not the same as `0`, `False`, or an empty string.

```python
result = None

print(result)
# None

print(type(result))
# <class 'NoneType'>
```

---
## 11. Checking Data Types

Python provides the built-in `type()` function to identify the data type of a variable.

### 11.1 Using the `type()` Function

**Syntax:**

```python
type(variable)
```

**Example:**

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

**Console Output:**

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

### 11.2 Checking Different Data Types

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

### 11.3 Using the `isinstance()` Function

The `isinstance()` function checks whether a value belongs to a particular data type.

**Syntax:**

```python
isinstance(value, data_type)
```

**Example:**

```python
age = 25

print(isinstance(age, int))
print(isinstance(age, str))
```

**Console Output:**

```text
True
False
```

### 11.4 Difference Between `type()` and `isinstance()`

| `type()` | `isinstance()` |
|---|---|
| Returns the exact type of an object. | Checks whether an object belongs to a specified type or its subclass. |
| Used to identify data types. | Used to validate data types. |
| Returns a type object. | Returns `True` or `False`. |
---

## 12. Type Conversion (Type Casting)

Type conversion means converting one data type into another.

Python supports two types of type conversion:

### 12.1 Implicit Type Conversion

Python automatically converts one data type into another when appropriate.

```python
a = 10
b = 5.5

result = a + b

print(result)
# 15.5

print(type(result))
# <class 'float'>
```

### 12.2 Explicit Type Conversion

The programmer manually converts a value using built-in functions.

| Function | Conversion |
|---|---|
| `int()` | Converts to integer |
| `float()` | Converts to float |
| `str()` | Converts to string |
| `bool()` | Converts to boolean |
| `list()` | Converts to list |
| `tuple()` | Converts to tuple |
| `set()` | Converts to set |
| `dict()` | Creates a dictionary from suitable key-value data |

### Example

```python
age = "25"

age = int(age)

print(age)
# 25

print(type(age))
# <class 'int'>
```

---

## 13. Mutable vs Immutable Data Types

Python data types can also be classified based on whether their values can be modified after creation.

### Mutable Data Types

Mutable objects can be modified after creation.

Examples:

- `list`
- `dict`
- `set`
- `bytearray`

```python
numbers = [10, 20, 30]

numbers[0] = 100

print(numbers)
# [100, 20, 30]
```

### Immutable Data Types

Immutable objects cannot be modified after creation.

Examples:

- `int`
- `float`
- `complex`
- `str`
- `tuple`
- `bool`
- `bytes`
- `frozenset`
- `range`

```python
name = "Python"

# Creates a new string instead of modifying the original.
name = name + " Programming"

print(name)
# Python Programming
```

---

## 14. Quick Revision Table

| Data Type | Example | Mutable / Immutable |
|---|---|---|
| `int` | `10` | Immutable |
| `float` | `10.5` | Immutable |
| `complex` | `2 + 3j` | Immutable |
| `str` | `"Hello"` | Immutable |
| `bool` | `True` | Immutable |
| `list` | `[1, 2, 3]` | Mutable |
| `tuple` | `(1, 2, 3)` | Immutable |
| `range` | `range(5)` | Immutable |
| `dict` | `{"a": 1}` | Mutable |
| `set` | `{1, 2, 3}` | Mutable |
| `frozenset` | `frozenset({1, 2})` | Immutable |
| `bytes` | `b"Hello"` | Immutable |
| `bytearray` | `bytearray(5)` | Mutable |
| `memoryview` | `memoryview(b"Hi")` | Depends on underlying object |
| `NoneType` | `None` | Immutable |

---

## 15. Important Points to Remember

1. Python is a dynamically typed programming language.
2. Every value in Python has a data type.
3. Use `type()` to check the data type of a value.
4. Python supports numeric, text, boolean, sequence, mapping, set, binary, and None data types.
5. Lists, dictionaries, and sets are mutable.
6. Strings, tuples, and numeric values are immutable.
7. Type casting converts values from one data type to another.
8. Dictionaries store data in key-value pairs.
9. Sets store unique elements.
10. `None` represents the absence of a value.

---

## 16. Practice Questions

1. What are data types in Python?
2. How many built-in data type categories does Python have?
3. What is the difference between `int` and `float`?
4. What is the difference between a list and a tuple?
5. What is the difference between a set and a dictionary?
6. What is the difference between mutable and immutable data types?
7. What is type casting?
8. What is the difference between implicit and explicit type conversion?
9. How can you check the data type of a variable?
10. What is the purpose of `None` in Python?

## 17. Quick Revision

| Category | Types / Examples |
|---|---|
| Numeric | `int`, `float`, `complex` |
| Text | `str` |
| Boolean | `bool` |
| Sequence | `list`, `tuple`, `range` |
| Mapping | `dict` |
| Set | `set`, `frozenset` |
| Binary | `bytes`, `bytearray`, `memoryview` |
| Special | `NoneType` |
| Mutable examples | `list`, `dict`, `set`, `bytearray` |
| Immutable examples | `int`, `float`, `str`, `tuple`, `bytes` |

**Conclusion:** Data types define how values are represented and which operations are available. Understanding mutability and type conversion is especially important.