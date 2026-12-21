# Tree Data Structure

A **tree** is a non-linear, hierarchical data structure made of nodes connected by edges. A tree with `n` nodes has `n - 1` edges when it is connected and acyclic.

## 1. Tree Terminology

- **Root:** The topmost node.
- **Parent:** A node that has children.
- **Child:** A node directly below a parent.
- **Leaf:** A node with no children.
- **Sibling:** Nodes with the same parent.
- **Depth:** Number of edges from the root to a node.
- **Height:** Number of edges on the longest downward path from a node to a leaf (some references count nodes instead; state the convention used).
- **Subtree:** A node together with its descendants.

## 2. Binary Tree

A **binary tree** is a tree in which each node has at most two children, commonly called `left` and `right`.

```python
class Node:
    def __init__(self, value):
        self.value = value
        self.left = None
        self.right = None

root = Node("A")
root.left = Node("B")
root.right = Node("C")
```

## 3. Tree Traversals

For this tree, root `A` has left child `B` and right child `C`.

- **Preorder:** Root, Left, Right.
- **Inorder:** Left, Root, Right.
- **Postorder:** Left, Right, Root.
- **Level order:** Visit nodes level by level.

```python
def preorder(node):
    if node is not None:
        print(node.value, end=" ")
        preorder(node.left)
        preorder(node.right)

preorder(root)
```

**Console Output:**

```text
A B C
```

## 4. Binary Search Tree

A **binary search tree (BST)** orders values so that values in the left subtree are smaller than the node and values in the right subtree are larger, under the chosen comparison rule. Implementations must define how duplicate values are handled.

Search, insertion, and deletion take `O(h)`, where `h` is the tree height. They are `O(log n)` for a balanced tree and can degrade to `O(n)` for a highly skewed tree.

## 5. Common Tree Types

- **Full binary tree:** Every node has either zero or two children.
- **Complete binary tree:** All levels are full except possibly the last, which is filled from left to right.
- **Perfect binary tree:** All internal nodes have two children and all leaves are at the same depth.
- **Balanced tree:** Height is kept within a defined bound relative to the number of nodes.
- **Binary search tree:** Maintains an ordering property for efficient search.

## 6. Applications

- File and folder hierarchies.
- HTML document object model (DOM).
- Search indexes and ordered data.
- Expression parsing.
- Decision trees and hierarchical classifications.

## 7. Important Points to Remember

1. Trees represent hierarchical relationships.
2. The root has no parent; leaves have no children.
3. A binary tree node has at most two children.
4. Traversal order determines how nodes are visited.
5. A BST is not automatically balanced.
6. BST operation complexity depends on tree height.

## 8. Practice Questions

1. Draw a tree and label its root, leaves, and siblings.
2. Explain the difference between a tree and a binary tree.
3. Write recursive preorder, inorder, and postorder traversals.
4. Explain why a skewed BST can have `O(n)` search time.
5. Compare full, complete, and perfect binary trees.
6. Give three real-world uses of trees.

## 9. Quick Revision

| Concept | Summary |
|---|---|
| Root | Topmost node |
| Leaf | Node without children |
| Edge | Connection between nodes |
| Binary tree | At most two children per node |
| Preorder | Root, Left, Right |
| Inorder | Left, Root, Right |
| Postorder | Left, Right, Root |
| BST | Ordered binary tree |