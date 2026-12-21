# Python Arrays

An **array** stores multiple elements in an indexed sequence. In Python, the standard-library `array` module provides compact arrays whose elements have the same numeric type. Python lists are more flexible and can store mixed types.

## 1. Creating an Array

```python
from array import array

numbers = array("i", [10, 20, 30, 40])
print(numbers)
print(numbers[0])
```

**Console Output:**

```text
array('i', [10, 20, 30, 40])
10
```

The type code (`"i"` above) specifies the element type. Supported type codes and their sizes can vary by platform; consult `array.typecodes` and the Python documentation for the current environment.

## 2. Common Array Operations

```python
from array import array

numbers = array("i", [10, 20, 30])
numbers.append(40)
numbers.insert(1, 15)
numbers.remove(30)
removed = numbers.pop()
print(numbers.tolist())
print(removed)
```

**Console Output:**

```text
[10, 15, 20]
40
```

Common operations include indexing, slicing, `append()`, `extend()`, `insert()`, `remove()`, `pop()`, `reverse()`, and `tolist()`.

## 3. Updating and Traversing

```python
from array import array

scores = array("i", [70, 80, 90])
scores[1] = 85
for score in scores:
    print(score)
```

**Console Output:**

```text
70
85
90
```

## 4. Array vs List

| Feature | `array.array` | `list` |
|---|---|---|
| Element types | One declared type code | Can contain mixed types |
| Storage | Compact typed numeric storage | General-purpose object references |
| Indexing | Supported | Supported |
| Resizing | Supported | Supported |
| Typical use | Large collections of simple typed values | General collections |

For numerical computing, libraries such as NumPy provide multidimensional arrays and vectorised operations; they are separate from the standard-library `array` module.

## 5. Two-Dimensional Data

The standard `array` module is one-dimensional. A list of lists can represent a simple matrix.

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6]
]
print(matrix[1][2])
```

**Console Output:**

```text
6
```

## 6. Time Complexity

Typical dynamic-array behaviour: indexing is `O(1)`, appending is amortised `O(1)`, searching is `O(n)`, and inserting or deleting near the beginning is `O(n)` because elements may need to shift.

## 7. Important Points to Remember

1. `array.array` stores elements using a single type code.
2. Arrays support indexing and can grow or shrink.
3. A Python list is not the same as an `array.array`.
4. Use NumPy for advanced numerical and multidimensional array operations when appropriate.
5. Type codes and their storage sizes are platform-dependent.

## 8. Practice Questions

1. Create an integer array with five values.
2. Read and update an element using its index.
3. Append, insert, and remove values.
4. Convert an array to a list using `tolist()`.
5. Explain two differences between a list and an array.
6. Represent a 2 × 3 matrix using nested lists.

## 9. Quick Revision

| Concept | Example |
|---|---|
| Import | `from array import array` |
| Create | `array("i", [1, 2, 3])` |
| Access | `numbers[0]` |
| Add | `numbers.append(4)` |
| Convert to list | `numbers.tolist()` |
| Element type | Defined by the type code |
