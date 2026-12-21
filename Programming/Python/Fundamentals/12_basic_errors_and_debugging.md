# Basic Errors and Debugging in Python

An error prevents a program from working as intended. Debugging is the process of finding, understanding, and fixing problems in a program.

## 1. Common Types of Errors

### 1.1 Syntax Errors

A syntax error occurs when code does not follow Python's grammar rules.

```python
if True
    print("Hello")
```

The missing colon causes a `SyntaxError`.

### 1.2 Indentation Errors

An indentation error occurs when Python finds an invalid indentation structure.

```python
if True:
print("Hello")
```

The body of the `if` statement must be indented.

### 1.3 Runtime Exceptions

An exception occurs while a program is running.

| Exception | Common cause |
|---|---|
| `NameError` | Using a name that has not been defined |
| `TypeError` | Applying an operation to an incompatible type |
| `ValueError` | Passing a value of the correct type but an invalid form |
| `ZeroDivisionError` | Dividing a number by zero |
| `IndexError` | Accessing an invalid sequence index |
| `KeyError` | Accessing a missing dictionary key |
| `FileNotFoundError` | Opening a file that does not exist at the given path |

### Example: Common Runtime Exceptions

```python
# NameError
print(username)

# ValueError
age = int("twenty")
```

Each statement raises an exception when executed because the name is undefined and the text cannot be converted to an integer.

## 2. Handling an Exception

Use `try` and `except` to handle an expected exception and allow the program to respond appropriately.

### Example: Handling Invalid Numeric Input

```python
try:
    age = int(input("Enter your age: "))
    print(f"Age: {age}")
except ValueError:
    print("Please enter a valid whole number.")
```

**Console Output (example input: `abc`):**

```text
Enter your age: abc
Please enter a valid whole number.
```

Catch specific exceptions where possible. Avoid using a bare `except` because it can hide unexpected problems.

## 3. Basic Debugging Process

1. Read the complete error message.
2. Identify the exception type and the line number in the traceback.
3. Inspect the relevant code and the values used on that line.
4. Reproduce the issue with a small input.
5. Fix the cause, then run the program again with normal and edge-case inputs.

## 4. Useful Debugging Techniques

- Use `print()` temporarily to inspect variable values.
- Check data types with `type()`.
- Use a debugger to set breakpoints and execute code step by step.
- Test boundary cases, empty values, and invalid input.
- Read the final line of a traceback to identify the exception type and message.

## 5. Important Points to Remember

1. Syntax errors are detected when Python parses invalid code.
2. Exceptions occur during program execution.
3. `IndentationError` is a type of `SyntaxError`.
4. Tracebacks show where an exception occurred and the call path.
5. `try` and `except` handle exceptions that a program can reasonably recover from.
6. Catch specific exceptions instead of hiding all errors with a broad handler.
7. Debugging means finding the cause, not just suppressing the error.

## 6. Practice Questions

1. Explain the difference between a syntax error and a runtime exception.
2. What causes a `NameError`?
3. When can a `ValueError` occur?
4. Write a program that handles invalid integer input.
5. What information does a traceback provide?
6. List the steps you would follow to debug a program that gives an unexpected result.
7. Explain why catching every exception with a bare `except` is usually a poor practice.

## 7. Quick Revision

| Term | Meaning |
|---|---|
| Syntax error | Code does not follow Python grammar |
| Exception | Problem raised during execution |
| Traceback | Call path and location information for an exception |
| `try` | Wraps code that may raise an exception |
| `except` | Handles a matching exception |
| Debugging | Finding and correcting the cause of a problem |
