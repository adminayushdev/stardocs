# Python Strings

A **string** (`str`) is an immutable sequence of Unicode characters used to represent text. Strings can contain letters, numbers, symbols, spaces, and other characters.

## 1. Creating Strings

Strings can be created with single, double, or triple quotes.

### Example: String Creation

```python
single = 'Python'
double = "Programming"
multiline = """Learn Python
step by step."""

print(single)
print(double)
print(multiline)
```

**Console Output:**

```text
Python
Programming
Learn Python
step by step.
```

## 2. Accessing Characters

Strings use zero-based indexing. Negative indexing starts from the end.

```python
language = "Python"

print(language[0])
print(language[-1])
```

**Console Output:**

```text
P
n
```

## 3. String Slicing

Slicing extracts part of a string using `string[start:stop:step]`. The stop index is excluded.

```python
word = "Programming"

print(word[0:7])
print(word[:4])
print(word[4:])
print(word[::-1])
```

**Console Output:**

```text
Program
Prog
ramming
gnimmargorP
```

## 4. Common String Methods

| Method | Purpose |
|---|---|
| `lower()` | Converts letters to lowercase |
| `upper()` | Converts letters to uppercase |
| `title()` | Capitalises the start of words |
| `capitalize()` | Capitalises the first character |
| `strip()` | Removes leading and trailing whitespace |
| `replace(old, new)` | Replaces matching text |
| `split()` | Splits a string into a list |
| `join(iterable)` | Joins strings using a separator |
| `find(value)` | Returns the first matching index, or `-1` |
| `count(value)` | Counts non-overlapping occurrences |
| `startswith(value)` | Checks the beginning of a string |
| `endswith(value)` | Checks the end of a string |

### Example: Using String Methods

```python
message = "  learn python  "

print(message.strip())
print(message.upper())
print(message.replace("python", "Java"))
print("red,green,blue".split(","))
print("-".join(["2026", "12", "21"]))
```

**Console Output:**

```text
learn python
  LEARN PYTHON  
  learn Java  
['red', 'green', 'blue']
2026-12-21
```

## 5. Checking String Content

Methods such as `isalpha()`, `isdigit()`, `isalnum()`, `isspace()`, `islower()`, and `isupper()` return Boolean results.

```python
print("Python".isalpha())
print("12345".isdigit())
print("Python123".isalnum())
print("   ".isspace())
```

**Console Output:**

```text
True
True
True
True
```

## 6. String Formatting

f-strings are a clear and convenient way to insert values into strings.

```python
name = "Ayush"
score = 92.456

print(f"{name} scored {score:.2f} marks.")
```

**Console Output:**

```text
Ayush scored 92.46 marks.
```

## 7. Strings Are Immutable

String characters cannot be changed directly. String methods return new strings rather than modifying the original string.

```python
language = "python"
updated = language.upper()

print(language)
print(updated)
```

**Console Output:**

```text
python
PYTHON
```

## 8. Important Points to Remember

1. A string is an immutable sequence of Unicode characters.
2. String indexing starts at `0`.
3. Negative indexes access characters from the end.
4. The stop index in a slice is excluded.
5. Most string methods return a new string.
6. `split()` returns a list; `join()` combines strings from an iterable.
7. Use `in` to check whether a substring exists.

## 9. Practice Questions

1. Create a string containing your full name and print its length.
2. Print the first and last characters of a string.
3. Extract the first five characters using slicing.
4. Reverse a string using slicing.
5. Convert a sentence to uppercase and lowercase.
6. Remove extra spaces from both ends of a string.
7. Count how many times a character appears in a string.
8. Split a comma-separated string into a list.
9. Join a list of words into a sentence.
10. Check whether a string contains only digits.

## 10. Quick Revision

| Concept | Example |
|---|---|
| Create | `name = "Python"` |
| Length | `len(name)` |
| Index | `name[0]` |
| Slice | `name[1:4]` |
| Reverse | `name[::-1]` |
| Convert case | `name.upper()` / `name.lower()` |
| Split | `text.split()` |
| Join | `" ".join(words)` |
| Membership | `"Py" in name` |
