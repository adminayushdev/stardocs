# Python Keywords

## 1. Introduction

Keywords are reserved words in Python that have special meanings and predefined purposes.

- Keywords are part of Python's syntax.
- They cannot be used as variable names, function names, or identifiers.
- Python keywords are case-sensitive.
- Each keyword has a specific purpose in programming.

### Example

```python
if age >= 18:
    print("Eligible")
```

In this example:
- `if` is a Python keyword.
- `print` is a built-in function.
- `age` is a variable.

---

## 2. Types of Python Keywords

Python keywords can be grouped according to their functionality.

### 2.1 Conditional Keywords

Used to make decisions in a program.

| Keyword | Description |
|---|---|
| `if` | Executes code when a condition is true. |
| `elif` | Checks another condition if the previous condition is false. |
| `else` | Executes code when previous conditions are false. |

**Example:**

```python
age = 20

if age >= 18:
    print("Adult")
elif age >= 13:
    print("Teenager")
else:
    print("Child")
```

### 2.2 Looping Keywords

Used to execute a block of code repeatedly.

| Keyword | Description |
|---|---|
| `for` | Iterates over a sequence. |
| `while` | Repeats code while a condition is true. |
| `break` | Terminates the nearest loop. |
| `continue` | Skips the current iteration. |

**Example:**

```python
for number in range(1, 6):

    if number == 3:
        continue

    print(number)
```

### 2.3 Function and Class Keywords

Used to define functions and classes.

| Keyword | Description |
|---|---|
| `def` | Defines a function. |
| `return` | Returns a value from a function. |
| `lambda` | Creates an anonymous function. |
| `class` | Defines a class. |
| `pass` | Acts as a placeholder for an empty code block. |

**Example:**

```python
def add(a, b):
    return a + b

result = add(10, 20)

print(result)
```

### 2.4 Logical Keywords

Used to perform logical operations.

| Keyword | Description |
|---|---|
| `and` | Returns true when both conditions are true. |
| `or` | Returns true when at least one condition is true. |
| `not` | Reverses a Boolean result. |

**Example:**

```python
age = 20
has_id = True

if age >= 18 and has_id:
    print("Access allowed")
```

### 2.5 Membership and Identity Keywords

Used to check membership and object identity.

| Keyword | Description |
|---|---|
| `in` | Checks whether a value exists in a sequence or collection. |
| `is` | Checks whether two references point to the same object. |

**Example:**

```python
numbers = [10, 20, 30]

print(20 in numbers)
# True

a = None

print(a is None)
# True
```

### 2.6 Exception Handling Keywords

Used to handle errors and exceptions.

| Keyword | Description |
|---|---|
| `try` | Defines a block that may raise an exception. |
| `except` | Handles an exception. |
| `finally` | Executes cleanup code regardless of whether an exception occurs. |
| `raise` | Explicitly raises an exception. |
| `assert` | Checks a condition and raises `AssertionError` if false. |

**Example:**

```python
try:
    number = int("abc")

except ValueError:
    print("Invalid input")

finally:
    print("Program completed")
```

### 2.7 Import Keywords

Used to import modules and their components.

| Keyword | Description |
|---|---|
| `import` | Imports a module. |
| `from` | Imports specific components from a module. |
| `as` | Creates an alias for an imported module or object. |

**Example:**

```python
import math as m

from random import randint

print(m.sqrt(25))
print(randint(1, 10))
```

### 2.8 Variable Scope Keywords

Used to work with variable scope.

| Keyword | Description |
|---|---|
| `global` | Refers to a variable defined at the module level. |
| `nonlocal` | Refers to a variable in an enclosing function scope. |

**Example:**

```python
x = 10

def change():
    global x
    x = 20

change()

print(x)
# 20
```

### 2.9 Special Value Keywords

| Keyword | Description |
|---|---|
| `True` | Represents the Boolean true value. |
| `False` | Represents the Boolean false value. |
| `None` | Represents the absence of a value. |

**Example:**

```python
is_active = True
is_completed = False
result = None
```

### 2.10 Asynchronous Programming Keywords

Used in asynchronous programming.

| Keyword | Description |
|---|---|
| `async` | Defines an asynchronous function. |
| `await` | Waits for an awaitable operation to complete. |

**Example:**

```python
import asyncio

async def greet():
    print("Hello Python")

asyncio.run(greet())
```

### 2.11 Context Management Keyword

| Keyword | Description |
|---|---|
| `with` | Manages resources using a context manager. |

**Example:**

```python
with open("data.txt", "w") as file:
    file.write("Hello Python")
```

### 2.12 Other Keywords

| Keyword | Description |
|---|---|
| `del` | Deletes a reference, variable, or collection item. |
| `yield` | Produces a value from a generator function. |

**Example:**

```python
def numbers():
    yield 10
    yield 20
    yield 30

for number in numbers():
    print(number)
```

---

## 3. Complete List of Python Keywords

The following table contains the hard keywords in modern Python (Python 3.13).

| No. | Keyword | Purpose |
|---:|---|---|
| 1 | `False` | Boolean false value |
| 2 | `None` | Represents no value |
| 3 | `True` | Boolean true value |
| 4 | `and` | Logical AND |
| 5 | `as` | Creates an alias |
| 6 | `assert` | Tests a condition |
| 7 | `async` | Defines asynchronous functions |
| 8 | `await` | Waits for an awaitable |
| 9 | `break` | Terminates a loop |
| 10 | `class` | Defines a class |
| 11 | `continue` | Skips an iteration |
| 12 | `def` | Defines a function |
| 13 | `del` | Deletes a reference or item |
| 14 | `elif` | Checks another condition |
| 15 | `else` | Defines an alternative block |
| 16 | `except` | Handles exceptions |
| 17 | `finally` | Defines cleanup code |
| 18 | `for` | Iterates over a sequence |
| 19 | `from` | Imports specific components |
| 20 | `global` | Declares a global variable |
| 21 | `if` | Checks a condition |
| 22 | `import` | Imports a module |
| 23 | `in` | Checks membership |
| 24 | `is` | Checks object identity |
| 25 | `lambda` | Creates an anonymous function |
| 26 | `nonlocal` | Refers to an enclosing variable |
| 27 | `not` | Logical NOT |
| 28 | `or` | Logical OR |
| 29 | `pass` | Acts as a placeholder |
| 30 | `raise` | Raises an exception |
| 31 | `return` | Returns a function value |
| 32 | `try` | Defines an exception-handling block |
| 33 | `while` | Repeats while a condition is true |
| 34 | `with` | Uses a context manager |
| 35 | `yield` | Produces generator values |

---

## 4. Soft Keywords in Python

Soft keywords are words that have special meanings only in particular contexts.

Unlike hard keywords, they can also be used as identifiers in other contexts.

Python 3.13 includes these soft keywords:

| Soft Keyword | Purpose |
|---|---|
| `match` | Starts structural pattern matching. |
| `case` | Defines a pattern-matching case. |
| `_` | Acts as a wildcard in pattern matching. |
| `type` | Introduces a type alias statement. |

### Example

```python
value = 10

match value:
    case 10:
        print("Value is 10")

    case _:
        print("Other value")
```

---

## 5. How to Get the List of Keywords in Python

Python provides the built-in `keyword` module to check reserved keywords.

### Example

```python
import keyword

print(keyword.kwlist)
```

### Check Whether a Word Is a Keyword

Use the `iskeyword()` function.

```python
import keyword

print(keyword.iskeyword("if"))
# True

print(keyword.iskeyword("hello"))
# False
```

### Check Soft Keywords

Use the `softkwlist` attribute.

```python
import keyword

print(keyword.softkwlist)
```

---

## 6. Keywords vs Identifiers

| Keywords | Identifiers |
|---|---|
| Reserved words in Python. | User-defined names. |
| Have predefined meanings. | Used to identify variables, functions, and classes. |
| Cannot be used as identifiers. | Can be created by programmers. |
| Examples: `if`, `for`, `while`. | Examples: `name`, `age`, `calculate`. |

### Example

```python
# Valid identifiers
name = "John"
age = 20

# 'if' is a keyword, so it cannot be used as a variable name.
```

---

## 7. Important Points to Remember

1. Keywords are reserved words in Python.
2. Keywords have predefined meanings.
3. Keywords cannot be used as variable names.
4. Python keywords are case-sensitive.
5. `True`, `False`, and `None` are keywords.
6. `and`, `or`, and `not` are logical keywords.
7. `if`, `elif`, and `else` are conditional keywords.
8. `for` and `while` are looping keywords.
9. Python provides the `keyword` module to identify keywords.
10. Soft keywords have special meanings only in specific contexts.

---

## 8. Practice Questions

1. What are keywords in Python?
2. Why can't we use keywords as variable names?
3. What is the difference between keywords and identifiers?
4. What is the purpose of `break` and `continue`?
5. What is the difference between `and`, `or`, and `not`?
6. What is the purpose of `pass`?
7. What is the difference between `return` and `yield`?
8. What are soft keywords?
9. How can we check whether a word is a keyword?
10. What is the purpose of the `global` and `nonlocal` keywords?

---

## 9. Conclusion

Python keywords are the building blocks of Python syntax. They help programmers define conditions, loops, functions, classes, exception handling, and other programming operations.

Understanding Python keywords is essential for writing correct and readable Python programs.

## 10. Quick Revision

| Group | Examples |
|---|---|
| Conditions | `if`, `elif`, `else` |
| Loops | `for`, `while`, `break`, `continue` |
| Functions and classes | `def`, `return`, `lambda`, `class` |
| Logic | `and`, `or`, `not` |
| Exceptions | `try`, `except`, `finally`, `raise` |
| Imports | `import`, `from`, `as` |
| Scope | `global`, `nonlocal` |
| Special values | `True`, `False`, `None` |

Use the `keyword` module to inspect the keywords supported by the installed Python version.