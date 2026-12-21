# Python Dictionaries

A **dictionary** is a mutable mapping that stores data as key-value pairs. Keys must be unique and hashable; values can be of any type.

## 1. Creating Dictionaries

```python
student = {
    "name": "Ayush",
    "course": "Python",
    "score": 90
}
empty = {}
```

## 2. Accessing Values

Use `dictionary[key]` or `get(key)`. Bracket access raises `KeyError` for a missing key; `get()` returns `None` or a supplied default.

```python
student = {"name": "Ayush", "score": 90}
print(student["name"])
print(student.get("age", "Not available"))
```

**Console Output:**

```text
Ayush
Not available
```

## 3. Adding, Updating, and Removing

```python
student = {"name": "Ayush", "score": 80}
student["course"] = "Python"
student["score"] = 95
student.pop("course")
del student["name"]
print(student)
```

**Console Output:**

```text
{'score': 95}
```

## 4. Common Dictionary Methods

| Method | Purpose |
|---|---|
| `get(key, default)` | Safely reads a value |
| `keys()` | Returns a view of keys |
| `values()` | Returns a view of values |
| `items()` | Returns key-value pairs |
| `update(other)` | Adds or updates entries |
| `pop(key)` | Removes a key and returns its value |
| `popitem()` | Removes and returns the last inserted pair |
| `setdefault(key, default)` | Returns value; inserts default if missing |
| `clear()` | Removes all entries |
| `copy()` | Creates a shallow copy |

## 5. Iterating Through a Dictionary

```python
student = {"name": "Ayush", "score": 95}
for key, value in student.items():
    print(key, value)
```

**Console Output:**

```text
name Ayush
score 95
```

Dictionaries preserve insertion order in modern Python versions.

## 6. Dictionary Comprehension

```python
squares = {number: number ** 2 for number in range(1, 5)}
print(squares)
```

**Console Output:**

```text
{1: 1, 2: 4, 3: 9, 4: 16}
```

## 7. Nested Dictionaries

```python
students = {
    "S01": {"name": "Asha", "marks": 88},
    "S02": {"name": "Ravi", "marks": 92}
}
print(students["S02"]["marks"])
```

**Console Output:**

```text
92
```

## 8. Dictionary Keys and Hashability

Immutable, hashable values such as strings, integers, and suitable tuples can be keys. Lists, sets, and dictionaries cannot be keys because they are mutable and unhashable.

If a key is assigned more than once, the later value replaces the earlier value.

## 9. Time Complexity

Key lookup, insertion, and deletion are typically `O(1)` on average and can be `O(n)` in worst-case collision scenarios. Iterating through all entries is `O(n)`.

## 10. Important Points to Remember

1. Dictionaries store key-value pairs.
2. Keys are unique and must be hashable.
3. Values can be any data type.
4. Use `get()` when a key may not exist.
5. Dictionaries preserve insertion order.
6. `items()` is useful when iterating over keys and values together.
7. A dictionary copy is shallow unless a deep-copy operation is used.

## 11. Practice Questions

1. Create a dictionary for a student with name, roll number, and marks.
2. Add a new key and update an existing value.
3. Safely read a key that may be missing.
4. Print all keys and values using a loop.
5. Count the frequency of each character in a string.
6. Merge two dictionaries.
7. Create a nested dictionary for three students and print one student's marks.
8. Explain why a list cannot be a dictionary key.

## 12. Quick Revision

| Concept | Example |
|---|---|
| Create | `user = {"name": "Ayush"}` |
| Read | `user["name"]` |
| Safe read | `user.get("age", 0)` |
| Add / update | `user["age"] = 22` |
| Delete | `user.pop("age")` |
| Iterate | `for key, value in user.items():` |
| Keys | Must be hashable and unique |
