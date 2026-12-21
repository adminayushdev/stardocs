# Linked Lists

A **linked list** is a linear data structure made of nodes. Each node stores data and a reference to the next node. Its nodes do not need to occupy contiguous memory locations.

## 1. Singly Linked List

Each node contains `data` and `next`. The first node is the **head**; the final node points to `None`.

## 2. Implementing a Node and Linked List

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class LinkedList:
    def __init__(self):
        self.head = None

    def append(self, data):
        new_node = Node(data)
        if self.head is None:
            self.head = new_node
            return
        current = self.head
        while current.next is not None:
            current = current.next
        current.next = new_node

    def display(self):
        current = self.head
        values = []
        while current is not None:
            values.append(str(current.data))
            current = current.next
        print(" -> ".join(values) + " -> None")

linked = LinkedList()
linked.append(10)
linked.append(20)
linked.append(30)
linked.display()
```

**Console Output:**

```text
10 -> 20 -> 30 -> None
```

## 3. Insertion and Deletion

- Insert at the beginning: point the new node to the current head, then update the head.
- Insert after a node: connect the new node to the successor, then connect the previous node to the new node.
- Delete the head: update the head to `head.next`.
- Delete a later node: find its predecessor and bypass the node being removed.

Always handle an empty list and missing values.

## 4. Types of Linked Lists

- **Singly linked list:** Each node points to the next node.
- **Doubly linked list:** Each node points to both previous and next nodes.
- **Circular linked list:** The final node links back to the first node.

## 5. Time Complexity

| Operation | Singly linked list |
|---|---:|
| Access by position | `O(n)` |
| Search by value | `O(n)` |
| Insert at head | `O(1)` |
| Delete at head | `O(1)` |
| Append without tail reference | `O(n)` |
| Append with tail reference | `O(1)` |

Deleting a known node may still require finding its predecessor in a singly linked list.

## 6. Linked List vs Python List

| Feature | Linked List | Python List |
|---|---|---|
| Storage | Nodes connected by references | Dynamic array of references |
| Index access | `O(n)` | `O(1)` |
| Insert at head | `O(1)` after locating position | `O(n)` |
| Extra memory | References per node | Dynamic-array capacity overhead |
| Practical use | Learning pointer-based structures | General-purpose collections |

## 7. Important Points to Remember

1. A linked list consists of nodes connected by references.
2. The head identifies the first node.
3. A singly linked list can be traversed only in the forward direction.
4. Accessing an arbitrary position requires traversal.
5. Keeping a tail reference makes append efficient.
6. Python's built-in list is not a linked list.

## 8. Practice Questions

1. Create a `Node` class with data and next attributes.
2. Implement insertion at the head.
3. Implement searching for a value.
4. Implement deletion of the head node.
5. Reverse a singly linked list iteratively.
6. Explain the difference between singly and doubly linked lists.
7. Compare linked-list indexing with Python-list indexing.

## 9. Quick Revision

| Concept | Summary |
|---|---|
| Node | Stores data and link(s) |
| Head | First node |
| Tail | Last node |
| Next | Reference to next node |
| Singly linked | One forward link |
| Doubly linked | Previous and next links |
| Circular | Last node links back to start |