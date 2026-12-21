# Conditional Statements

## 1. Introduction

Conditional statements are used in programming to make decisions based on specific conditions.

They allow a program to execute different blocks of code depending on whether a condition is `True` or `False`.

**Example:** If it is raining, take an umbrella. Otherwise, go without one.

## 2. Types of Conditional Statements

There are four common types of conditional statements:

1. `if` Statement
2. `if-else` Statement
3. `if-elif-else` Statement
4. Nested `if` Statement

## 3. If Statement

The `if` statement executes a block of code only when the given condition is true.

### Syntax

```python
if condition:
    # Code to execute
```

### Example

```python
age = 18

if age >= 18:
    print("You are eligible to vote.")
```

**Console Output:**
```text
You are eligible to vote.
```

## 4. If-Else Statement

The `if-else` statement executes one block of code when the condition is true and another block when it is false.

### Syntax

```python
if condition:
    # Executes if condition is True
else:
    # Executes if condition is False
```

### Example

```python
number = 7

if number % 2 == 0:
    print("Even Number")
else:
    print("Odd Number")
```

**Console Output:**
```text
Odd Number
```

## 5. If-Elif-Else Statement

The `if-elif-else` statement is used to check multiple conditions.

- `if` checks the first condition.
- `elif` checks additional conditions.
- `else` executes when all conditions are false.

### Syntax

```python
if condition1:
    # Code block 1
elif condition2:
    # Code block 2
elif condition3:
    # Code block 3
else:
    # Default code block
```

### Example

```python
marks = 85

if marks >= 90:
    print("Grade A")
elif marks >= 75:
    print("Grade B")
elif marks >= 50:
    print("Grade C")
else:
    print("Fail")
```

**Console Output:**
```text
Grade B
```

## 6. Nested If Statement

A nested `if` statement means writing an `if` statement inside another `if` statement.

It is useful when one condition needs to be checked only after another condition is satisfied.

### Syntax

```python
if condition1:
    if condition2:
        # Code to execute
    else:
        # Alternative code
else:
    # Outer condition is False
```

### Example

```python
age = 20
has_id = True

if age >= 18:
    if has_id:
        print("Entry allowed")
    else:
        print("ID required")
else:
    print("Entry not allowed")
```

**Console Output:**
```text
Entry allowed
```

## 7. Comparison Operators

Comparison operators are used to compare two values and return either `True` or `False`.

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal to | `a == b` |
| `!=` | Not equal to | `a != b` |
| `>` | Greater than | `a > b` |
| `<` | Less than | `a < b` |
| `>=` | Greater than or equal to | `a >= b` |
| `<=` | Less than or equal to | `a <= b` |

## 8. Logical Operators

Logical operators combine multiple conditions.

| Operator | Meaning | Description |
|---|---|---|
| `and` | Logical AND | True when both conditions are true. |
| `or` | Logical OR | True when at least one condition is true. |
| `not` | Logical NOT | Reverses the result. |

### Example

```python
age = 20
has_id = True

if age >= 18 and has_id:
    print("Access Granted")
```

**Console Output:**
```text
Access Granted
```

## 9. Truthy and Falsy Values

Conditions can use values other than `True` and `False`. Python evaluates values by their truth value.

Common falsy values include `False`, `None`, numeric zero, and empty strings or collections. Most other values are truthy.

### Example: Checking an Empty String

```python
username = ""

if username:
    print("Username provided")
else:
    print("Username is empty")
```

**Console Output:**

```text
Username is empty
```

## 10. Important Points to Remember

1. Conditional statements help programs make decisions.
2. Python uses indentation to define code blocks.
3. A colon (`:`) is required after `if`, `elif`, and `else`.
4. The `elif` statement can be used multiple times.
5. The `else` statement is optional.
6. Conditions are evaluated by truth value; comparison expressions normally produce `True` or `False`.
7. Nested conditions allow multiple levels of decision-making.

## 11. Summary

| Statement | Purpose |
|---|---|
| `if` | Checks a single condition. |
| `if-else` | Chooses between two alternatives. |
| `if-elif-else` | Checks multiple conditions. |
| Nested `if` | Checks conditions inside other conditions. |

## 12. Practice Questions

1. Write a program to check whether a number is positive or negative.
2. Write a program to check whether a number is even or odd.
3. Write a program to find the greatest of two numbers.
4. Write a program to find the greatest of three numbers.
5. Write a program to check whether a student has passed or failed.
6. Write a program to calculate grades based on marks.
7. Write a program to check whether a year is a leap year.

---

## 13. Quick Revision

| Structure | Purpose |
|---|---|
| `if` | Runs a block when a condition is truthy |
| `if-else` | Selects between two paths |
| `if-elif-else` | Selects from multiple paths |
| Nested `if` | Checks a condition inside another condition |
| `and` / `or` / `not` | Combines or reverses conditions |
| Truthy / falsy | Values Python treats as true or false in conditions |

**Conclusion:** Conditional statements allow programs to choose actions based on conditions.