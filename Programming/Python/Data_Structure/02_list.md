# Python Lists

A **list** is an ordered, mutable collection that can store items of different data types. Lists allow duplicate values.

## 1. Creating Lists

```python
numbers = [10, 20, 30, 40]
mixed = [1, "Python", 3.5, True]
empty = []

print(numbers)
print(mixed)
```

**Console Output:**

```text
[10, 20, 30, 40]
[1, 'Python', 3.5, True]
```

## 2. Accessing Items

Lists use zero-based indexing and support negative indexing and slicing.

```python
fruits = ["apple", "banana", "mango", "orange"]
print(fruits[0])
print(fruits[-1])
print(fruits[1:3])
```

**Console Output:**

```text
apple
orange
['banana', 'mango']
```

## 3. Updating and Removing Items

```python
items = ["pen", "book", "bag"]
items[1] = "notebook"
items.append("pencil")
items.remove("pen")
del items[0]
print(items)
```

**Console Output:**

```text
['bag', 'pencil']
```

`remove(value)` removes the first matching value and raises `ValueError` if it is absent. `pop(index)` removes and returns an item; without an index it removes the last item.

## 4. Common List Methods

| Method | Purpose |
|---|---|
| `append(x)` | Adds one item at the end |
| `extend(iterable)` | Adds all items from an iterable |
| `insert(i, x)` | Inserts an item at an index |
| `remove(x)` | Removes the first matching value |
| `pop(i)` | Removes and returns an item |
| `clear()` | Removes all items |
| `index(x)` | Returns the first matching index |
| `count(x)` | Counts occurrences |
| `sort()` | Sorts the list in place |
| `reverse()` | Reverses the list in place |
| `copy()` | Creates a shallow copy |

## 5. List Operations

```python
a = [1, 2]
b = [3, 4]
print(a + b)
print(a * 2)
print(2 in a)
print(len(a))
```

**Console Output:**

```text
[1, 2, 3, 4]
[1, 2, 1, 2]
True
2
```

## 6. Iterating Through a List

```python
colours = ["red", "green", "blue"]
for colour in colours:
    print(colour)
```

**Console Output:**

```text
red
green
blue
```

Use `enumerate(items)` when both the index and value are needed.

## 7. List Comprehension

A list comprehension creates a list from an iterable in a concise way.

```python
squares = [number ** 2 for number in range(1, 5)]
evens = [number for number in range(1, 7) if number % 2 == 0]
print(squares)
print(evens)
```

**Console Output:**

```text
[1, 4, 9, 16]
[2, 4, 6]
```

## 8. Nested Lists

A list can contain other lists. Nested lists are often used to represent tables or matrices.

```python
matrix = [[1, 2], [3, 4]]
print(matrix[1][0])
```

**Console Output:**

```text
3
```

## 9. Copying Lists

Assignment creates another reference to the same list. Use `copy()` or slicing for a shallow copy. Nested mutable objects remain shared in a shallow copy.

```python
original = [10, 20]
reference = original
copied = original.copy()
original.append(30)
print(reference)
print(copied)
```

**Console Output:**

```text
[10, 20, 30]
[10, 20]
```

## 10. Time Complexity

For a Python list with `n` elements:

| Operation | Typical complexity |
|---|---:|
| Index access / update | `O(1)` |
| Append at end | Amortised `O(1)` |
| Pop from end | `O(1)` |
| Search by value | `O(n)` |
| Insert / delete near beginning | `O(n)` |
| Sort | `O(n log n)` |

## 11. Important Points to Remember

1. Lists are ordered, mutable, and allow duplicates.
2. Lists can contain values of different types.
3. `append()` adds one item; `extend()` adds items from an iterable.
4. `sort()` changes the list; `sorted()` returns a new sorted list.
5. Assignment does not copy a list; it creates another reference.
6. List comprehensions are useful for simple transformations and filters.

## 12. Practice Questions

1. Create a list of five numbers and print the first and last items.
2. Add two items, update one item, and remove one item.
3. Find the largest and smallest values without using `max()` or `min()`.
4. Count how many times a given value appears.
5. Reverse a list without using `reverse()` or slicing.
6. Create a list of squares using comprehension.
7. Remove duplicate values while preserving the original order.
8. Represent a 3 × 3 matrix using nested lists and print its diagonal.

## 13. Quick Revision

| Concept | Example |
|---|---|
| Create | `values = [1, 2, 3]` |
| Access | `values[0]` |
| Add | `values.append(4)` |
| Remove | `values.pop()` |
| Length | `len(values)` |
| Iterate | `for value in values:` |
| Comprehension | `[x * 2 for x in values]` |
| Mutable | `values[0] = 99` |
