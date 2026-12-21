# Python Sets

A **set** is an unordered collection of unique, hashable elements. Sets are mutable; `frozenset` is the immutable set type.

## 1. Creating Sets

```python
numbers = {1, 2, 3, 2}
empty_set = set()
fixed_set = frozenset([1, 2, 3])
print(numbers)
print(len(numbers))
```

**Console Output:**

```text
{1, 2, 3}
3
```

Set display order is not guaranteed. Use `set()` to create an empty set; `{}` creates an empty dictionary.

## 2. Adding and Removing Elements

```python
colours = {"red", "green"}
colours.add("blue")
colours.update(["yellow", "black"])
colours.discard("pink")
colours.remove("red")
print("green" in colours)
print(len(colours))
```

**Console Output:**

```text
True
4
```

`remove(value)` raises `KeyError` if the value is absent; `discard(value)` does not.

## 3. Set Operations

Let `A = {1, 2, 3}` and `B = {3, 4, 5}`.

| Operation | Operator | Result |
|---|---|---|
| Union | `A | B` | `{1, 2, 3, 4, 5}` |
| Intersection | `A & B` | `{3}` |
| Difference | `A - B` | `{1, 2}` |
| Symmetric difference | `A ^ B` | `{1, 2, 4, 5}` |

### Example: Set Operations

```python
A = {1, 2, 3}
B = {3, 4, 5}
print(sorted(A | B))
print(sorted(A & B))
print(sorted(A - B))
print(sorted(A ^ B))
```

**Console Output:**

```text
[1, 2, 3, 4, 5]
[3]
[1, 2]
[1, 2, 4, 5]
```

## 4. Subsets and Supersets

```python
small = {1, 2}
large = {1, 2, 3}
print(small.issubset(large))
print(large.issuperset(small))
print(small.isdisjoint({4, 5}))
```

**Console Output:**

```text
True
True
True
```

## 5. Set Comprehension

```python
squares = {number ** 2 for number in range(1, 6)}
print(sorted(squares))
```

**Console Output:**

```text
[1, 4, 9, 16, 25]
```

## 6. Common Methods

| Method | Purpose |
|---|---|
| `add(x)` | Adds one element |
| `update(items)` | Adds elements from an iterable |
| `remove(x)` | Removes an element; errors if absent |
| `discard(x)` | Removes an element if present |
| `pop()` | Removes and returns an arbitrary element |
| `clear()` | Removes all elements |
| `union()` | Returns the union |
| `intersection()` | Returns the intersection |
| `difference()` | Returns the difference |
| `symmetric_difference()` | Returns elements in either set but not both |

## 7. Time Complexity

Membership checks, insertion, and removal are typically `O(1)` on average, but can be `O(n)` in the worst case. Iterating over all elements is `O(n)`.

## 8. Important Points to Remember

1. Sets store unique elements and do not provide positional indexing.
2. Elements must be hashable; lists and dictionaries cannot be set elements.
3. Sets are useful for removing duplicates and testing membership.
4. Set order is not guaranteed.
5. `remove()` raises an error for a missing item; `discard()` does not.
6. Use `sorted()` when deterministic display order is needed.

## 9. Practice Questions

1. Create a set from a list containing duplicate values.
2. Find the union and intersection of two sets.
3. Find elements present in one set but not another.
4. Check whether one set is a subset of another.
5. Remove duplicates from a list using a set.
6. Find common characters between two words.
7. Explain why a list cannot be stored inside a set.

## 10. Quick Revision

| Concept | Example |
|---|---|
| Create | `values = {1, 2, 3}` |
| Empty set | `values = set()` |
| Add | `values.add(4)` |
| Membership | `2 in values` |
| Union | `A | B` |
| Intersection | `A & B` |
| Difference | `A - B` |
| Unique values | `set(items)` |
