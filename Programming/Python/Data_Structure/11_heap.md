# Heaps and Priority Queues

A **heap** is a specialised tree-based data structure that satisfies the heap property. A binary heap is commonly stored in an array. A **priority queue** removes items according to priority rather than strictly by arrival time.

## 1. Min-Heap and Max-Heap

- **Min-heap:** Every parent is less than or equal to its children. The minimum value is at the root.
- **Max-heap:** Every parent is greater than or equal to its children. The maximum value is at the root.

A heap is not a fully sorted array; it only guarantees the parent-child heap property.

## 2. Python Min-Heap with `heapq`

Python's `heapq` module provides a min-heap using a regular list.

```python
import heapq

numbers = [7, 2, 9, 1, 5]
heapq.heapify(numbers)
print(heapq.heappop(numbers))
heapq.heappush(numbers, 3)
print(heapq.heappop(numbers))
```

**Console Output:**

```text
1
2
```

## 3. Priority Queue Example

```python
import heapq

jobs = []
heapq.heappush(jobs, (2, "Send report"))
heapq.heappush(jobs, (1, "Fix urgent issue"))
heapq.heappush(jobs, (3, "Archive files"))

while jobs:
    priority, job = heapq.heappop(jobs)
    print(priority, job)
```

**Console Output:**

```text
1 Fix urgent issue
2 Send report
3 Archive files
```

For equal priorities, tuple fields after the priority are compared. Add a unique sequence number if jobs should not be compared directly.

## 4. Common `heapq` Functions

| Function | Purpose |
|---|---|
| `heapify(list)` | Converts a list into a heap in place |
| `heappush(heap, item)` | Adds an item |
| `heappop(heap)` | Removes and returns the smallest item |
| `heappushpop(heap, item)` | Pushes an item and pops the smallest |
| `heapreplace(heap, item)` | Pops the smallest, then pushes the new item |
| `nlargest(k, items)` | Returns the largest `k` items |
| `nsmallest(k, items)` | Returns the smallest `k` items |

## 5. Time Complexity

| Operation | Typical complexity |
|---|---:|
| Find minimum | `O(1)` |
| Insert | `O(log n)` |
| Remove minimum | `O(log n)` |
| Build heap with `heapify` | `O(n)` |

## 6. Applications

- Task scheduling by priority.
- Finding the smallest or largest `k` values.
- Dijkstra's shortest-path algorithm.
- Event simulation.
- Heap sort.

## 7. Important Points to Remember

1. A binary heap is a complete binary tree.
2. A min-heap keeps the smallest item at the root.
3. A heap is not fully sorted.
4. Python's `heapq` implements a min-heap.
5. Use negative priorities or a suitable wrapper when a max-heap is required in versions without a dedicated max-heap API.
6. Priority queue order is based on priority, not insertion time.

## 8. Practice Questions

1. Convert a list into a min-heap using `heapify()`.
2. Insert three values and remove the smallest value.
3. Build a priority queue for support tickets.
4. Explain why a heap is not the same as a sorted list.
5. State the time complexity of insertion and removal in a binary heap.
6. Find the three largest numbers using `nlargest()`.

## 9. Quick Revision

| Concept | Summary |
|---|---|
| Min-heap | Smallest item at root |
| Max-heap | Largest item at root |
| Priority queue | Removes by priority |
| Python module | `heapq` |
| Peek minimum | `heap[0]` when non-empty |
| Insert | `heappush()` |
| Remove minimum | `heappop()` |