# Python Loops

## 1. What Are Loops in Python?

Loops in Python are used to execute a block of code repeatedly until a specific condition is met or all items in a sequence have been processed.

**Why do we use loops?**
- To avoid writing repetitive code.
- To automate repetitive tasks.
- To iterate over sequences such as lists, tuples, and strings.
- To make programs shorter and more efficient.

## 2. Types of Loops in Python

Python provides two main types of loops:

1. `for` Loop
2. `while` Loop

---

## 3. For Loop

A `for` loop is used to iterate over a sequence (such as a list, tuple, string, or range).

### Syntax

```python
for variable in sequence:
    # Code to execute
```

### Example 1: Print Numbers

```python
for i in range(1, 6):
    print(i)
```

**Console Output:**

```text
1
2
3
4
5
```

### Example 2: Iterate Through a List

```python
fruits = ["Apple", "Banana", "Mango"]

for fruit in fruits:
    print(fruit)
```

**Console Output:**

```text
Apple
Banana
Mango
```

### Understanding the `range()` Function

The `range()` function generates a sequence of numbers.

| Syntax | Description |
|---|---|
| `range(5)` | Numbers from 0 to 4 |
| `range(1, 6)` | Numbers from 1 to 5 |
| `range(1, 10, 2)` | Numbers from 1 to 9, with a step of 2 |

---

## 4. While Loop

A `while` loop repeatedly executes a block of code as long as a given condition is `True`.

### Syntax

```python
while condition:
    # Code to execute
```

### Example 1: Print Numbers

```python
i = 1

while i <= 5:
    print(i)
    i += 1
```

**Console Output:**

```text
1
2
3
4
5
```

### Example 2: Countdown

```python
count = 5

while count > 0:
    print(count)
    count -= 1

print("Done!")
```

**Console Output:**

```text
5
4
3
2
1
Done!
```

---

## 5. Loop Control Statements

Python provides three important loop control statements.

### 1. Break Statement

The `break` statement terminates the loop immediately.

```python
for i in range(1, 6):
    if i == 3:
        break
    print(i)
```

**Console Output:**

```text
1
2
```

### 2. Continue Statement

The `continue` statement skips the current iteration and moves to the next iteration.

```python
for i in range(1, 6):
    if i == 3:
        continue
    print(i)
```

**Console Output:**

```text
1
2
4
5
```

### 3. Pass Statement

The `pass` statement does nothing. It is used as a placeholder when a statement is required syntactically.

```python
for i in range(1, 6):
    if i == 3:
        pass
    print(i)
```

**Console Output:**

```text
1
2
3
4
5
```

---

## 6. Nested Loops

A nested loop is a loop inside another loop.

### Example

```python
for i in range(1, 4):
    for j in range(1, 3):
        print(i, j)
```

**Console Output:**

```text
1 1
1 2
2 1
2 2
3 1
3 2
```

---

## 7. Difference Between For Loop and While Loop

| For Loop | While Loop |
|---|---|
| Used to iterate over a sequence. | Used to repeat code while a condition is true. |
| Commonly used when the number of iterations is known. | Commonly used when the number of iterations is unknown. |
| Iterates through items automatically. | Requires condition management. |
| Uses `for` keyword. | Uses `while` keyword. |

---

## 8. Infinite Loop

An infinite loop is a loop that never stops because its condition always remains `True`.

### Example

```python
while True:
    print("Hello Python")
```

**Note:** Be careful when creating infinite loops. Use `break` or another stopping condition when needed.

---

## 9. The `else` Clause in Loops

The `else` block after a `for` or `while` loop runs when the loop completes normally. It does not run when the loop exits using `break`.

### Example: `for-else`

```python
for number in range(1, 4):
    print(number)
else:
    print("Loop completed")
```

**Console Output:**

```text
1
2
3
Loop completed
```

## 10. Important Points to Remember

- Python has two main loops: `for` and `while`.
- Indentation is mandatory inside loops.
- The `range()` function is commonly used with `for` loops.
- The `break` statement terminates a loop.
- The `continue` statement skips the current iteration.
- The `pass` statement acts as a placeholder.
- A loop inside another loop is called a nested loop.
- Always ensure that a `while` loop has an appropriate stopping condition.

---

## 11. Practice Questions

1. Print numbers from 1 to 10 using a `for` loop.
2. Print even numbers between 1 and 20.
3. Print the multiplication table of any number.
4. Find the sum of numbers from 1 to 100.
5. Reverse a number using a `while` loop.
6. Calculate the factorial of a number.
7. Print all elements of a list.
8. Print this pattern using nested loops:

```text
*
* *
* * *
* * * *
```
9. Explain the difference between `break`, `continue`, and `pass`.
10. Demonstrate a `for-else` loop and explain when its `else` block runs.

## 12. Quick Revision

| Concept | Purpose |
|---|---|
| `for` | Iterates over an iterable |
| `while` | Repeats while a condition is true |
| `range()` | Generates a sequence of integers |
| `break` | Exits the nearest loop |
| `continue` | Skips to the next iteration |
| `pass` | Does nothing; acts as a placeholder |
| Nested loop | A loop inside another loop |
| Loop `else` | Runs after normal completion, not after `break` |