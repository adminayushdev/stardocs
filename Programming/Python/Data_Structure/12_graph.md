# Graph Data Structure

A **graph** is a non-linear data structure consisting of **vertices** (nodes) connected by **edges**. Graphs model relationships and networks.

## 1. Graph Terminology

- **Vertex:** A node in the graph.
- **Edge:** A connection between two vertices.
- **Directed graph:** Edges have a direction.
- **Undirected graph:** Edges have no direction.
- **Weighted graph:** Edges carry values such as cost or distance.
- **Path:** A sequence of connected vertices.
- **Cycle:** A path that returns to its starting vertex.
- **Degree:** Number of incident edges; directed graphs distinguish in-degree and out-degree.

## 2. Graph Representations

### Adjacency List

Stores each vertex with a list of its neighbours. This is usually space-efficient for sparse graphs.

```python
graph = {
    "A": ["B", "C"],
    "B": ["A", "D"],
    "C": ["A"],
    "D": ["B"]
}
print(graph["A"])
```

**Console Output:**

```text
['B', 'C']
```

### Adjacency Matrix

A two-dimensional matrix records whether an edge exists (or its weight). It uses `O(V²)` space for `V` vertices.

## 3. Breadth-First Search (BFS)

BFS visits vertices level by level and uses a queue.

```python
from collections import deque

def bfs(graph, start):
    visited = {start}
    queue = deque([start])

    while queue:
        vertex = queue.popleft()
        print(vertex, end=" ")
        for neighbour in graph[vertex]:
            if neighbour not in visited:
                visited.add(neighbour)
                queue.append(neighbour)

bfs(graph, "A")
```

**Console Output:**

```text
A B C D
```

## 4. Depth-First Search (DFS)

DFS explores one path as far as possible before backtracking. It can be implemented with recursion or an explicit stack.

```python
def dfs(graph, start, visited=None):
    if visited is None:
        visited = set()
    if start in visited:
        return
    visited.add(start)
    print(start, end=" ")
    for neighbour in graph[start]:
        dfs(graph, neighbour, visited)

dfs(graph, "A")
```

**Console Output:**

```text
A B D C
```

Traversal order depends on the order in which neighbours are stored.

## 5. Time and Space Complexity

For an adjacency-list graph, BFS and DFS take `O(V + E)` time, where `V` is the number of vertices and `E` is the number of edges. The adjacency list uses `O(V + E)` space. An adjacency matrix uses `O(V²)` space.

## 6. Applications

- Social networks and relationship maps.
- Road, transport, and navigation networks.
- Computer and communication networks.
- Dependency graphs and project scheduling.
- Recommendation systems.

## 7. Important Points to Remember

1. Graphs model relationships between vertices.
2. Edges may be directed, undirected, weighted, or unweighted.
3. Adjacency lists suit sparse graphs; matrices provide constant-time edge checks at `O(V²)` storage cost.
4. BFS uses a queue; DFS uses a stack or recursion.
5. Track visited vertices to avoid repeatedly exploring cycles.
6. Traversal order can depend on neighbour ordering.

## 8. Practice Questions

1. Draw a directed and an undirected graph with four vertices.
2. Represent a graph using an adjacency list.
3. Build an adjacency matrix for a small undirected graph.
4. Implement BFS using `deque`.
5. Implement iterative DFS using a stack.
6. Explain the difference between BFS and DFS.
7. Give three real-world examples of graphs.

## 9. Quick Revision

| Concept | Summary |
|---|---|
| Vertex | Node |
| Edge | Connection |
| Directed | Edge has direction |
| Weighted | Edge has a cost/value |
| Adjacency list | Neighbour collection per vertex |
| BFS | Queue-based traversal |
| DFS | Stack/recursion-based traversal |
| Complexity | `O(V + E)` with adjacency lists |