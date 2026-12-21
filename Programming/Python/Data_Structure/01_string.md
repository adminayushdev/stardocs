# Python Strings

A **string** (`str`) is an immutable sequence of Unicode characters. It is used to store and process text.

## 1. Creating Strings

```python
single = 'Python'
double = "Data Structures"
multiline = """Learn Python
step by step."""

print(single)
print(double)
print(multiline)
```

**Console Output:**

```text
Python
Data Structures
Learn Python
step by step.
```

## 2. Indexing

String indexing starts at `0`. Negative indexes count from the end.

```python
word = "PYTHON"
print(word[0])
print(word[-1])
```

**Console Output:**

```text
P
N
```

## 3. Slicing

Syntax: `string[start:stop:step]`. The `stop` index is excluded.

```python
word = "PYTHON"
print(word[1:4])
print(word[:3])
print(word[::2])
print(word[::-1])
```

**Console Output:**

```text
YTH
PYT
PTO
NOHTYP
```

## 4. Common String Operations

| Operation / Method | Purpose |
|---|---|
| `len(text)` | Returns the number of characters |
| `text.lower()` | Converts to lowercase |
| `text.upper()` | Converts to uppercase |
| `text.strip()` | Removes leading and trailing whitespace |
| `text.replace(old, new)` | Replaces matching text |
| `text.split()` | Splits text into a list |
| `separator.join(items)` | Joins strings with a separator |
| `text.find(value)` | Finds a substring; returns `-1` if absent |
| `text.count(value)` | Counts occurrences |
| `value in text` | Checks substring membership |

## 5. Immutability

Strings cannot be changed in place. Methods return a new string.

```python
name = "ayush"
new_name = name.capitalize()
print(name)
print(new_name)
```

**Console Output:**

```text
ayush
Ayush
```

## 6. Iterating Through a String

```python
for character in "CAT":
    print(character)
```

**Console Output:**

```text
C
A
T
```

## 7. Time Complexity

For a string of length `n`, indexing is typically `O(1)`, while searching, counting, and creating a sliced or modified string are generally `O(n)`.

## 8. Important Points to Remember

1. Strings are ordered and immutable.
2. Indexing starts at zero; negative indexing starts from the end.
3. The stop index in slicing is excluded.
4. Strings contain Unicode text.
5. String methods do not modify the original string.
6. Repeated string concatenation in a large loop can be inefficient; consider collecting pieces and using `join()`.

## 9. Practice Questions

1. Create a string and print its length.
2. Print its first, last, and middle characters.
3. Reverse a string using slicing.
4. Count the number of times a character occurs.
5. Check whether a word is a palindrome.
6. Remove extra spaces from a sentence.
7. Split a sentence into words and join them using hyphens.

## 10. Quick Revision

| Concept | Example |
|---|---|
| Create | `text = "Python"` |
| Length | `len(text)` |
| Index | `text[0]` |
| Slice | `text[1:4]` |
| Reverse | `text[::-1]` |
| Membership | `"Py" in text` |
| Immutable | `text[0] = "J"` is not allowed |
