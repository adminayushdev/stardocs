# Python Operators

Operators are special symbols or keywords used to perform operations on values and variables. The values on which operators work are called **operands**.

### Example

```python
a = 10
b = 5

print(a + b)
```

**Console Output:**

```text
15
```

Here, `+` is the operator, while `a` and `b` are the operands.

---

## 1. Types of Operators in Python

Python operators are commonly grouped into the following categories:

| Category | Purpose |
|---|---|
| Arithmetic | Performs mathematical calculations. |
| Assignment | Assigns or updates variable values. |
| Comparison | Compares two values. |
| Logical | Combines or reverses conditions. |
| Identity | Checks whether two references point to the same object. |
| Membership | Checks whether a value exists in a collection. |
| Bitwise | Performs operations on the binary representations of integers. |

---

## 2. Arithmetic Operators

Arithmetic operators perform mathematical calculations.

| Operator | Name | Description | Example |
|---|---|---|---|
| `+` | Addition | Adds two values. | `10 + 5 = 15` |
| `-` | Subtraction | Subtracts the right value from the left. | `10 - 5 = 5` |
| `*` | Multiplication | Multiplies two values. | `10 * 5 = 50` |
| `/` | Division | Divides and returns a float. | `10 / 5 = 2.0` |
| `//` | Floor division | Returns the quotient rounded down. | `10 // 3 = 3` |
| `%` | Modulus | Returns the remainder. | `10 % 3 = 1` |
| `**` | Exponentiation | Raises a value to a power. | `2 ** 3 = 8` |

### Example

```python
a = 10
b = 3

print(a + b)
print(a - b)
print(a * b)
print(a / b)
print(a // b)
print(a % b)
print(a ** b)
```

**Console Output:**

```text
13
7
30
3.3333333333333335
3
1
1000
```

**Important:** Floor division rounds down toward negative infinity. For example, `-10 // 3` gives `-4`, not `-3`.

---

## 3. Assignment Operators

Assignment operators assign values to variables or update their existing values.

| Operator | Example | Equivalent Expression |
|---|---|---|
| `=` | `x = 10` | Assigns 10 to `x`. |
| `+=` | `x += 5` | `x = x + 5` |
| `-=` | `x -= 5` | `x = x - 5` |
| `*=` | `x *= 5` | `x = x * 5` |
| `/=` | `x /= 5` | `x = x / 5` |
| `//=` | `x //= 5` | `x = x // 5` |
| `%=` | `x %= 5` | `x = x % 5` |
| `**=` | `x **= 2` | `x = x ** 2` |
| `&=` | `x &= 3` | `x = x & 3` |
| `|=` | `x |= 3` | `x = x | 3` |
| `^=` | `x ^= 3` | `x = x ^ 3` |
| `>>=` | `x >>= 1` | `x = x >> 1` |
| `<<=` | `x <<= 1` | `x = x << 1` |
| `:=` | `(n := 5)` | Assigns a value within an expression. |

### Example

```python
x = 10

x += 5
print(x)

x *= 2
print(x)

x -= 4
print(x)
```

**Console Output:**

```text
15
30
26
```

### Example: Assignment Expression (Walrus Operator)

The walrus operator `:=` assigns a value to a variable as part of an expression.

```python
if (number := 10) > 5:
    print(number)
```

**Console Output:**

```text
10
```

---

## 4. Comparison Operators

Comparison operators compare two values and return a Boolean result: `True` or `False`.

| Operator | Name | Example |
|---|---|---|
| `==` | Equal to | `10 == 10` → `True` |
| `!=` | Not equal to | `10 != 5` → `True` |
| `>` | Greater than | `10 > 5` → `True` |
| `<` | Less than | `5 < 10` → `True` |
| `>=` | Greater than or equal to | `10 >= 10` → `True` |
| `<=` | Less than or equal to | `5 <= 10` → `True` |

### Example

```python
a = 10
b = 5

print(a == b)
print(a != b)
print(a > b)
print(a < b)
print(a >= b)
print(a <= b)
```

**Console Output:**

```text
False
True
True
False
True
False
```

### Example: Chained Comparisons

Python allows multiple comparisons in one expression.

```python
age = 20

print(18 <= age <= 60)
```

**Console Output:**

```text
True
```

This is equivalent to checking both `18 <= age` and `age <= 60`.

---

## 5. Logical Operators

Logical operators combine conditions or reverse a Boolean condition.

| Operator | Description |
|---|---|
| `and` | True when both conditions are true. |
| `or` | True when at least one condition is true. |
| `not` | Reverses the truth value. |

### Truth Table

| A | B | A and B | A or B |
|---|---|---|---|
| True | True | True | True |
| True | False | False | True |
| False | True | False | True |
| False | False | False | False |

| A | not A |
|---|---|
| True | False |
| False | True |

### Example

```python
a = 10
b = 5

print(a > 5 and b < 10)
print(a < 5 or b < 10)
print(10 and 5)
print(0 or 5)
print(not(a > 5))
```

**Console Output:**

```text
True
True
5
5
False
```

**Important:** The `and` and `or` operators use short-circuit evaluation. They may return one of their operands rather than always returning a Boolean value.

### Example

```python
a = 10
b = 5

print(10 and 5)
print(0 or 5)
```

**Console Output:**

```text
5
5
```

---

## 6. Identity Operators

Identity operators check whether two variables refer to the same object in memory.

| Operator | Description |
|---|---|
| `is` | Returns True if both references point to the same object. |
| `is not` | Returns True if the references point to different objects. |

### Example

```python
a = [10, 20, 30]
b = a
c = [10, 20, 30]

print(a is b)
print(a is c)
print(a is not c)
```

**Console Output:**

```text
True
False
True
```

**Important:** Use `==` to compare values and `is` to check object identity. For example, use `value is None` to check whether a value is `None`.

### Example

```python
a = [1, 2, 3]
b = [1, 2, 3]

print(a == b)  # True (same values)
print(a is b)  # False (different objects)
```

**Console Output:**

```text
True
False
```
---

## 7. Membership Operators

Membership operators check whether a value exists in a sequence or collection, such as a string, list, tuple, set, or dictionary.

| Operator | Description |
|---|---|
| `in` | Returns True if the value is present. |
| `not in` | Returns True if the value is absent. |

### Example: List Membership

```python
numbers = [10, 20, 30, 40]

print(20 in numbers)
print(50 in numbers)
print(50 not in numbers)
```

**Console Output:**

```text
True
False
True
```

### Example: String Membership

```python
message = "Hello Python"

print("Python" in message)
print("Java" not in message)
```

**Console Output:**

```text
True
True
```

**Important:** For dictionaries, membership checks keys by default, not values.

---

## 8. Bitwise Operators

Bitwise operators perform operations on the binary representations of integers.

| Operator | Name | Description |
|---|---|---|
| `&` | AND | Sets a bit to 1 if both bits are 1. |
| `|` | OR | Sets a bit to 1 if at least one bit is 1. |
| `^` | XOR | Sets a bit to 1 if the bits are different. |
| `~` | NOT | Inverts the bits. |
| `<<` | Left shift | Shifts bits to the left. |
| `>>` | Right shift | Shifts bits to the right. |

### Example

```python
a = 5
b = 3

print(a & b)
print(a | b)
print(a ^ b)
print(~a)
print(a << 1)
print(a >> 1)
```

**Console Output:**

```text
1
7
6
-6
10
2
```

### Binary Explanation

```text
5 = 0101
3 = 0011

AND = 0001 = 1
OR  = 0111 = 7
XOR = 0110 = 6
```

**Important:** Python integers have arbitrary precision. The bitwise NOT operation follows the rule `~x == -(x + 1)`.

---

## 9. Operator Precedence

Operator precedence determines the order in which Python evaluates operators in an expression.

| Priority | Operators | Description |
|---:|---|---|
| 1 | `()`, indexing, attribute access | Grouping and access |
| 2 | `**` | Exponentiation |
| 3 | `+x`, `-x`, `~x` | Unary operators |
| 4 | `*`, `/`, `//`, `%`, `@` | Multiplicative |
| 5 | `+`, `-` | Additive |
| 6 | `<<`, `>>` | Shifts |
| 7 | `&` | Bitwise AND |
| 8 | `^` | Bitwise XOR |
| 9 | `|` | Bitwise OR |
| 10 | Comparisons, `in`, `is` | Comparisons |
| 11 | `not` | Logical NOT |
| 12 | `and` | Logical AND |
| 13 | `or` | Logical OR |
| 14 | `if ... else` | Conditional expression |
| 15 | `lambda` | Lambda expression |
| 16 | `:=` | Assignment expression |

### Example

```python
result = 10 + 5 * 2

print(result)
```

**Console Output:**

```text
20
```

Multiplication is evaluated before addition.

### Example: Using Parentheses

```python
result = (10 + 5) * 2

print(result)
```

**Console Output:**

```text
30
```

Parentheses can be used to make the intended evaluation order clear.

---

## 10. Difference Between Commonly Confused Operators

| Operators | Difference |
|---|---|
| `=` and `==` | `=` assigns a value; `==` compares values. |
| `is` and `==` | `is` checks identity; `==` checks equality. |
| `/` and `//` | `/` performs true division; `//` performs floor division. |
| `and` and `&` | `and` performs logical operations; `&` performs bitwise AND. |
| `or` and `|` | `or` performs logical operations; `|` performs bitwise OR. |

---

## 11. Important Points to Remember

1. Operators perform operations on values and variables.
2. The values used by operators are called operands.
3. Arithmetic operators perform mathematical calculations.
4. Assignment operators assign or update variable values.
5. Comparison operators return Boolean results.
6. Logical operators combine or reverse conditions.
7. Identity operators check whether references point to the same object.
8. Membership operators check whether an element exists in a collection.
9. Bitwise operators work with the binary representations of integers.
10. Operator precedence determines the order of evaluation.
11. Use `==` for value comparison and `is` for identity checks.
12. Parentheses help control and clarify evaluation order.

---

## 12. Practice Questions

### Basic Questions

1. What are operators in Python?
2. What are operands?
3. Explain the different types of Python operators.
4. What is the difference between `/` and `//`?
5. What is the purpose of the modulus operator?
6. What is the difference between `=` and `==`?

### Intermediate Questions

7. Explain the difference between logical and bitwise operators.
8. What is the difference between `is` and `==`?
9. Explain membership operators with examples.
10. What is operator precedence?
11. What is short-circuit evaluation?
12. Explain the walrus operator `:=`.

### Programming Questions

13. Write a program to perform all arithmetic operations on two numbers.
14. Write a program to check whether a number is greater than, less than, or equal to another number.
15. Write a program using logical operators to check multiple conditions.
16. Write a program to check whether an element exists in a list.
17. Write a program demonstrating identity operators.
18. Write a program demonstrating bitwise operators.
19. Predict the result of an expression containing multiple operators.
20. Write a program using compound assignment operators.

---

## 13. Quick Revision

| Operator Category | Operators |
|---|---|
| Arithmetic | `+`, `-`, `*`, `/`, `//`, `%`, `**` |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=` |
| Comparison | `==`, `!=`, `>`, `<`, `>=`, `<=` |
| Logical | `and`, `or`, `not` |
| Identity | `is`, `is not` |
| Membership | `in`, `not in` |
| Bitwise | `&`, `|`, `^`, `~`, `<<`, `>>` |

**Conclusion:** Python operators are essential for performing calculations, comparing values, making decisions, checking membership, and manipulating binary data. Understanding them is important for writing effective Python programs.
