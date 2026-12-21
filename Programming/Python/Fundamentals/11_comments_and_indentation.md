# Python Comments and Indentation

Comments explain code to readers and are ignored by Python during normal execution. Indentation defines the structure of Python code blocks.

## 1. Single-Line Comments

A `#` symbol starts a comment. Text after it on the same line is ignored by Python.

### Example: Single-Line Comment

```python
# Display a greeting
print("Hello, Python!")  # Inline comment
```

**Console Output:**

```text
Hello, Python!
```

## 2. Multi-Line Explanations

Python does not have a separate multi-line comment syntax. Use `#` on each line for a multi-line comment.

```python
# Calculate the total price.
# The values are in rupees.
price = 250
quantity = 2
print(price * quantity)
```

**Console Output:**

```text
500
```

Triple-quoted strings are string literals, not true comments. They are commonly used as docstrings when placed at the start of a module, class, or function.

## 3. What Is Indentation?

Indentation means the spaces at the beginning of a line. Python uses indentation to group statements into blocks after statements such as `if`, `for`, `while`, `def`, and `class`.

### Example: Correct Indentation

```python
age = 20

if age >= 18:
    print("Adult")
    print("Eligible based on age")

print("Program finished")
```

**Console Output:**

```text
Adult
Eligible based on age
Program finished
```

## 4. Indentation Rules

- Use consistent indentation throughout a code block.
- The Python style guide recommends four spaces per indentation level.
- Do not mix tabs and spaces.
- Indent the statements that belong to a block.
- A statement after a block returns to the appropriate outer indentation level.

### Example: Incorrect Indentation

```python
if True:
print("This line is not indented")
```

This raises an `IndentationError` because the body of the `if` statement is not indented.

## 5. Important Points to Remember

1. `#` begins a single-line comment.
2. Comments should explain intent or non-obvious decisions, not repeat every line.
3. Python uses indentation to identify code blocks.
4. Four spaces per indentation level is the recommended convention.
5. Inconsistent indentation can raise `IndentationError` or change program logic.
6. Triple-quoted strings are string literals; docstrings are used for documentation.

## 6. Practice Questions

1. Add a comment above a program that calculates the area of a rectangle.
2. Write a program containing an inline comment.
3. Explain why indentation is required in Python.
4. Rewrite a poorly indented `if-else` example correctly.
5. What is the recommended number of spaces per indentation level?
6. Explain the difference between a comment and a docstring.

## 7. Quick Revision

| Syntax / Rule | Purpose |
|---|---|
| `# comment` | Adds a comment |
| Four spaces | Recommended indentation level |
| Indented block | Groups statements under a compound statement |
| Docstring | Documents a module, class, or function |
