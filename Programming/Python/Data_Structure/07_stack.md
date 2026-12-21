# Stack Data Structure

A **stack** is a linear data structure that follows **LIFO (Last In, First Out)**. The last element added is the first one removed.

## 1. Core Operations

| Operation | Meaning |
|---|---|
| `push` | Add an item to the top |
| `pop` | Remove and return the top item |
| `peek` / `top` | Read the top item without removing it |
| `is_empty` | Check whether the stack has no items |

## 2. Stack Using a Python List

Use `append()` to push and `pop()` to remove from the end.

```python
stack = []
stack.append("A")
stack.append("B")
stack.append("C")
print(stack.pop())
print(stack[-1])
print(stack)
```

**Console Output:**

```text
C
B
['A', 'B']
```

Check that a stack is not empty before using `pop()` or `stack[-1]`.

## 3. Stack Class Example

```python
class Stack:
    def __init__(self):
        self._items = []

    def push(self, item):
        self._items.append(item)

    def pop(self):
        if self.is_empty():
            raise IndexError("pop from empty stack")
        return self._items.pop()

    def peek(self):
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._items[-1]

    def is_empty(self):
        return len(self._items) == 0

stack = Stack()
stack.push(10)
stack.push(20)
print(stack.peek())
print(stack.pop())
```

**Console Output:**

```text
20
20
```

## 4. Time Complexity

For a list-backed stack, `push` is amortised `O(1)`, while `pop` and `peek` are `O(1)` at the end of the list. Searching for an arbitrary item is `O(n)`.

## 5. Applications

- Undo and redo operations.
- Browser history navigation patterns.
- Function calls and recursion (call stack).
- Expression parsing and balanced-bracket checking.
- Depth-first search (DFS).

## 6. Important Points to Remember

1. A stack follows LIFO.
2. Insertions and removals happen at the same end, called the top.
3. Python list `append()` and `pop()` are suitable for a simple stack.
4. Handle the empty-stack case to avoid errors.
5. `collections.deque` is another useful option for queue and stack operations.

## 7. Practice Questions

1. Implement `push`, `pop`, `peek`, and `is_empty`.
2. Reverse a string using a stack.
3. Check whether brackets in an expression are balanced.
4. Simulate an undo feature using a stack.
5. Explain LIFO with a real-world example.

## 8. Quick Revision

| Concept | Summary |
|---|---|
| Principle | LIFO |
| Insert | Push |
| Remove | Pop |
| Read top | Peek |
| List implementation | `append()` / `pop()` |
| Common use | Undo, recursion, DFS |