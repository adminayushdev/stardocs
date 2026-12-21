# Queue Data Structure

A **queue** is a linear data structure that follows **FIFO (First In, First Out)**. The first element added is the first one removed.

## 1. Core Operations

| Operation | Meaning |
|---|---|
| `enqueue` | Add an item at the rear |
| `dequeue` | Remove an item from the front |
| `front` / `peek` | Read the front item |
| `is_empty` | Check whether the queue is empty |

## 2. Queue Using `collections.deque`

A `deque` supports efficient appends and pops at both ends. It is a good default for a FIFO queue.

```python
from collections import deque

queue = deque()
queue.append("A")
queue.append("B")
queue.append("C")
print(queue.popleft())
print(queue[0])
print(list(queue))
```

**Console Output:**

```text
A
B
['B', 'C']
```

Avoid repeatedly using `list.pop(0)` for a large queue because removing the first list element shifts the remaining elements.

## 3. Queue Class Example

```python
from collections import deque

class Queue:
    def __init__(self):
        self._items = deque()

    def enqueue(self, item):
        self._items.append(item)

    def dequeue(self):
        if self.is_empty():
            raise IndexError("dequeue from empty queue")
        return self._items.popleft()

    def front(self):
        if self.is_empty():
            raise IndexError("front of empty queue")
        return self._items[0]

    def is_empty(self):
        return len(self._items) == 0

queue = Queue()
queue.enqueue(10)
queue.enqueue(20)
print(queue.front())
print(queue.dequeue())
```

**Console Output:**

```text
10
10
```

## 4. Types of Queues

- **Simple queue:** Inserts at the rear and removes from the front.
- **Circular queue:** Treats the storage as circular to reuse freed positions.
- **Priority queue:** Removes items according to priority rather than arrival order.
- **Deque:** Allows insertion and removal at both ends.

## 5. Time Complexity

With `collections.deque`, append at the rear and `popleft()` at the front are approximately `O(1)`. Searching for an arbitrary item is `O(n)`.

## 6. Applications

- Task scheduling and request processing.
- Breadth-first search (BFS).
- Print queues and message processing.
- Buffers and producer-consumer workflows.

## 7. Important Points to Remember

1. A queue follows FIFO.
2. Enqueue adds at the rear; dequeue removes from the front.
3. `collections.deque` provides efficient operations at both ends.
4. Handle attempts to remove or inspect an item from an empty queue.
5. A priority queue does not necessarily follow FIFO order.

## 8. Practice Questions

1. Implement enqueue, dequeue, front, and is_empty.
2. Simulate a line of people waiting for service.
3. Explain the difference between a stack and a queue.
4. Why is `deque` preferable to `list.pop(0)` for a queue?
5. Describe how BFS uses a queue.

## 9. Quick Revision

| Concept | Summary |
|---|---|
| Principle | FIFO |
| Insert | Enqueue |
| Remove | Dequeue |
| Front | Oldest queued item |
| Python implementation | `collections.deque` |
| Common use | Scheduling, buffering, BFS |