# Python Tuples

A **tuple** is an ordered, immutable collection. It can contain duplicate values and items of different data types.

## 1. Creating Tuples

```python
coordinates = (10, 20)
colours = ("red", "green", "blue")
empty = ()
single_item = (5,)
```

A single-item tuple requires a trailing comma. Parentheses can often be omitted when tuple packing is unambiguous.

## 2. Accessing and Slicing

```python
data = (10, 20, 30, 40)
print(data[0])
print(data[-1])
print(data[1:3])
```

**Console Output:**

```text
10
40
(20, 30)
```

## 3. Tuple Packing and Unpacking

```python
person = "Ayush", 22, "Developer"
name, age, role = person
print(name)
print(age)
print(role)
```

**Console Output:**

```text
Ayush
22
Developer
```

The number of unpacking targets must match the number of values, unless starred unpacking is used.

```python
first, *middle, last = (1, 2, 3, 4)
print(first, middle, last)
```

**Console Output:**

```text
1 [2, 3] 4
```

## 4. Tuple Methods and Operations

Tuples provide two main methods: `count(value)` and `index(value)`.

```python
values = (10, 20, 10, 30)
print(values.count(10))
print(values.index(20))
print(20 in values)
print(len(values))
```

**Console Output:**

```text
2
1
True
4
```

## 5. Immutability

Tuple item references cannot be reassigned after creation. However, a tuple may contain a mutable object, and that object's contents can change.

```python
data = ([1, 2], "Python")
data[0].append(3)
print(data)
```

**Console Output:**

```text
([1, 2, 3], 'Python')
```

## 6. When to Use Tuples

- Store a fixed group of related values, such as coordinates.
- Return multiple values from a function.
- Represent records that should not be structurally changed.
- Use as dictionary keys when all contained elements are hashable.

## 7. Tuple vs List

| Feature | Tuple | List |
|---|---|---|
| Syntax | `(1, 2)` | `[1, 2]` |
| Mutability | Immutable | Mutable |
| Methods | Few | Many |
| Typical use | Fixed collection | Changeable collection |
| Hashable | Sometimes, if all items are hashable | No |

## 8. Time Complexity

Index access is typically `O(1)`. Membership checks, `count()`, and `index()` are `O(n)` because they may scan the tuple.

## 9. Important Points to Remember

1. Tuples are ordered and immutable.
2. Duplicate values are allowed.
3. Use a comma to create a single-item tuple.
4. Tuple unpacking assigns elements to variables.
5. A tuple can contain mutable objects; immutability is not deep.
6. A tuple is hashable only when all its elements are hashable.

## 10. Practice Questions

1. Create a tuple containing five numbers.
2. Access the second and last elements.
3. Create a single-item tuple correctly.
4. Unpack a tuple into variables.
5. Count how many times a value occurs.
6. Explain why a tuple containing a list can still show changed list contents.
7. Compare a tuple and a list for a fixed collection of coordinates.

## 11. Quick Revision

| Concept | Example |
|---|---|
| Create | `data = (10, 20, 30)` |
| Single item | `item = (10,)` |
| Access | `data[0]` |
| Slice | `data[1:]` |
| Unpack | `a, b = (1, 2)` |
| Count | `data.count(10)` |
| Immutable | `data[0] = 99` is not allowed |
