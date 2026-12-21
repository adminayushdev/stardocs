# Python Functions

## 1. What Is a Function?

A function is a reusable block of code that performs a specific task.

Functions help us:
- Avoid code repetition.
- Organize code.
- Improve readability.
- Break complex problems into smaller tasks.

## 2. Syntax of a Function

```python
def function_name(parameters):
    # Function body
    return result
```

**Explanation:**
- `def`: Keyword used to define a function.
- `function_name`: Name of the function.
- `parameters`: Inputs passed to the function.
- `return`: Sends a result back to the caller.

## 3. Creating and Calling a Function

```python
def greet():
    print("Hello, World!")

greet()
```

**Console Output:**
```text
Hello, World!
```

## 4. Types of Functions

### 4.1 Built-in Functions

Functions already provided by Python.

Examples:

```python
print("Hello")
len("Python")
type(10)
max(10, 20, 30)
min(10, 20, 30)
sum([1, 2, 3])
```

### 4.2 User-defined Functions

Functions created by programmers using the `def` keyword.

```python
def add():
    a = 10
    b = 20
    print(a + b)

add()
```

## 5. Function Parameters and Arguments

- **Parameter:** A variable defined in a function.
- **Argument:** An actual value passed to a function.

```python
def greet(name):  # Parameter
    print("Hello", name)

greet("Rahul")    # Argument
```

## 6. Types of Function Arguments

### 6.1 Positional Arguments

Arguments are passed according to their position.

```python
def add(a, b):
    print(a + b)

add(10, 20)
```

### 6.2 Keyword Arguments

Arguments are passed using parameter names.

```python
def student(name, age):
    print(name, age)

student(age=20, name="Rahul")
```

### 6.3 Default Arguments

Parameters have default values.

```python
def greet(name="Guest"):
    print("Hello", name)

greet()
greet("Rahul")
```

### 6.4 Variable-length Arguments

**`*args` — Multiple positional arguments**

```python
def add(*numbers):
    print(sum(numbers))

add(10, 20, 30, 40)
```

**`**kwargs` — Multiple keyword arguments**

```python
def student(**details):
    print(details)

student(name="Rahul", age=20)
```

## 7. Return Statement

The `return` statement sends a value back from a function.

```python
def add(a, b):
    return a + b

result = add(10, 20)
print(result)
```

**Console Output:**
```text
30
```

### Print vs Return

| `print()` | `return` |
|---|---|
| Displays output. | Sends a value back. |
| Does not return the displayed value. | Can return a value. |
| Mainly used for displaying information. | Used for further computation. |

## 8. Lambda Functions

A lambda function is a small anonymous function defined using the `lambda` keyword.

**Syntax:**

```python
lambda arguments: expression
```

**Example:**

```python
square = lambda x: x * x

print(square(5))
```

**Console Output:**
```text
25
```

## 9. Recursive Functions

A recursive function is a function that calls itself.

```python
def factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)

print(factorial(5))
```

**Console Output:**
```text
120
```

## 10. Scope of Variables

### Local Variables

Variables created inside a function.

```python
def example():
    x = 10
    print(x)

example()
```

### Global Variables

Variables created outside a function.

```python
x = 100

def example():
    print(x)

example()
```

## 11. Docstrings

A docstring describes what a function does.

```python
def add(a, b):
    """Return the sum of two numbers."""
    return a + b

print(add(10, 20))
```

Access the docstring:

```python
print(add.__doc__)
```

## 12. Best Practices

- Use meaningful function names.
- Keep functions focused on one task.
- Avoid unnecessary code repetition.
- Use docstrings to explain functions.
- Return values when they are needed for further operations.
- Follow Python naming conventions (`snake_case`).

## 13. Important Points to Remember

1. Define a function with `def` and call it using its name followed by parentheses.
2. Parameters are names in a function definition; arguments are values passed to a call.
3. `return` sends a result to the caller; `print()` displays information.
4. A function without an explicit `return` returns `None`.
5. `*args` collects extra positional arguments; `**kwargs` collects extra keyword arguments.
6. Recursive functions need a base case to stop recursion.

## 14. Practice Questions

1. Create a function to add two numbers.
2. Create a function to check whether a number is even or odd.
3. Create a function to find the largest of three numbers.
4. Create a function to calculate factorial.
5. Create a function to reverse a string.
6. Create a function using `*args` to calculate the sum.
7. Create a lambda function to calculate the cube of a number.
8. Create a recursive function to calculate the sum of natural numbers.

---

## 15. Quick Revision

| Concept | Summary |
|---|---|
| Define | `def greet():` |
| Call | `greet()` |
| Parameter | Name in the function definition |
| Argument | Value passed to a function |
| Return | Sends a value back to the caller |
| `*args` | Collects extra positional arguments |
| `**kwargs` | Collects extra keyword arguments |
| Lambda | Small anonymous function expression |
| Recursion | A function calling itself |
| Docstring | Documentation string describing an object |