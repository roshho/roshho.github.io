---
layout: reference
title: LeetCode prep
description: A reference for data structure complexity and common LeetCode algorithms with Python examples.
permalink: /leetcode-prep/
---

# Data structure complexity

`n` is the number of stored items. Time costs are for one operation unless specified.

| Container | Read or find | Insert | Delete | Storage |
| --- | --- | --- | --- | --- |
| Python list | Index `O(1)`, search by value `O(n)` | Append `O(1)` amortized, front or middle `O(n)` | End `O(1)` amortized, front or middle `O(n)` | `O(n)` |
| Sorted list | Index `O(1)`, binary search `O(log n)` | `O(n)` worst case | `O(n)` worst case | `O(n)` |
| Hash map or set | Key lookup or membership `O(1)` average | `O(1)` average, amortized | `O(1)` average | `O(n)` |
| Stack (Python list) | Peek at top `O(1)` | Push `O(1)` amortized | Pop `O(1)` amortized | `O(n)` |
| Queue or deque | Peek at either end `O(1)`, search by value `O(n)` | Either end `O(1)` | Either end `O(1)` | `O(n)` |
| Linked list | Index or search by value `O(n)` | `O(1)` with the insertion position | `O(1)` with the node and any needed predecessor | `O(n)` |
| Min-heap | Peek at minimum `O(1)`, search by value `O(n)` | `O(log n)` | Pop minimum `O(log n)` | `O(n)` |
| Balanced binary search tree | Find a key `O(log n)` | `O(log n)` | `O(log n)` | `O(n)` |

## Reading and building in bulk

| Operation | Time |
| --- | --- |
| Visit all items in any container above | `O(n)` |
| Read a balanced binary search tree in sorted order | `O(n)` |
| Build a balanced binary search tree with individual inserts | `O(n log n)` worst case |
| Build a min-heap with `heapify` | `O(n)` |
| Build a min-heap with individual pushes | `O(n log n)` worst case |
| Pop all items from a min-heap in sorted order | `O(n log n)` |

## Graph storage

`n` is the number of vertices, `m` is the number of edges, and `d` is the number of neighbors of the source vertex for an edge lookup.

| Representation | Check for an edge | Storage |
| --- | --- | --- |
| Edge list | `O(m)` | `O(m)` for the edges |
| Adjacency list | `O(d)` with a list of neighbors | `O(n + m)` |
| Adjacency matrix | `O(1)` | `O(n²)` |

With an adjacency list, BFS and DFS take `O(n + m)` time and `O(n)` extra space for a full traversal.

## Input storage and extra space

For Kth Largest Element, the input list takes `O(n)` storage. The size-`k` heap uses `O(k)` extra space.

## Algorithm examples

### BFS and DFS path setup

The traversal examples use a directed adjacency list. A vertex missing from the dictionary has no outgoing edges. BFS and iterative DFS use `parent` to track both discovered vertices and the edge used to reach each one.

```python
graph = {
    "A": ["B", "C"],
    "B": ["D"],
    "C": ["F"],
    "D": ["E"],
    "E": ["F"],
}


def build_path(parent, start, goal):
    path = [goal]
    while path[-1] != start:
        path.append(parent[path[-1]])
    return path[::-1]
```

### BFS for a shortest path in an unweighted graph

A FIFO queue explores vertices in order of increasing distance from the start. The first time BFS discovers a vertex, it has found a path with the fewest edges. Return `None` if the goal is unreachable.

```python
from collections import deque


def bfs(graph, start, goal):
    queue = deque([start])
    parent = {start: start}

    while queue:
        node = queue.popleft()
        if node == goal:
            return build_path(parent, start, goal)

        for neighbor in graph.get(node, []):
            if neighbor not in parent:
                parent[neighbor] = node
                queue.append(neighbor)

    return None


assert bfs(graph, "A", "F") == ["A", "C", "F"]
```

### DFS for any path, using an explicit stack

A LIFO stack explores a branch before returning to other candidates. The route it finds can use more edges than the BFS route.

```python
def dfs_iterative(graph, start, goal):
    stack = [start]
    parent = {start: start}

    while stack:
        node = stack.pop()
        if node == goal:
            return build_path(parent, start, goal)

        for neighbor in reversed(graph.get(node, [])):
            if neighbor not in parent:
                parent[neighbor] = node
                stack.append(neighbor)

    return None


assert dfs_iterative(graph, "A", "F") == ["A", "B", "D", "E", "F"]
```

### DFS for any path, using recursion

The call stack holds the current branch. When a branch fails, remove its last vertex from the path and keep it in `visited` so cycles cannot cause repeated visits.

```python
def dfs_recursive(graph, start, goal):
    visited = set()
    path = []

    def visit(node):
        visited.add(node)
        path.append(node)
        if node == goal:
            return True

        for neighbor in graph.get(node, []):
            if neighbor not in visited and visit(neighbor):
                return True

        path.pop()
        return False

    return path if visit(start) else None


assert dfs_recursive(graph, "A", "F") == ["A", "B", "D", "E", "F"]
```

All three searches take `O(n + m)` time and `O(n)` extra space in the worst case. Recursive DFS uses a frame per vertex on its current branch and is subject to Python's recursion limit.

### Greedy scheduling for the most non-overlapping meetings

Sort meetings by end time and pick the earliest-finishing meeting compatible with the current schedule. Finishing as early as possible leaves the most time for later meetings. Each meeting has positive duration, and one may start when another ends. Sorting takes `O(n log n)` time and `O(n)` extra space.

```python
def schedule_meetings(meetings):
    selected = []
    last_end = float("-inf")

    for start, end in sorted(meetings, key=lambda meeting: meeting[1]):
        if start >= last_end:
            selected.append((start, end))
            last_end = end

    return selected


assert schedule_meetings([(1, 4), (2, 3), (3, 5)]) == [(2, 3), (3, 5)]
```

### Min-heap for the kth-largest number

Keep the `k` largest numbers seen so far. The min-heap root is the smallest among those `k` numbers. Assume `1 <= k <= len(numbers)`. Time is `O(n log(k + 1))` and extra space is `O(k)`.

```python
from heapq import heappush, heapreplace


def kth_largest(numbers, k):
    heap = []

    for number in numbers:
        if len(heap) < k:
            heappush(heap, number)
        elif number > heap[0]:
            heapreplace(heap, number)

    return heap[0]


assert kth_largest([3, 2, 1, 5, 6, 4], 2) == 5
```

### Max-heap for repeatedly taking the two heaviest stones

Store negative weights in Python's min-heap so the heaviest stone comes out first. Smash the two heaviest stones and put their weight difference back if it is positive. Time is `O(n log n)` and extra space is `O(n)`.

```python
from heapq import heapify, heappop, heappush


def last_stone_weight(stones):
    heap = [-weight for weight in stones]
    heapify(heap)

    while len(heap) > 1:
        heaviest = -heappop(heap)
        next_heaviest = -heappop(heap)
        if heaviest > next_heaviest:
            heappush(heap, -(heaviest - next_heaviest))

    return -heap[0] if heap else 0


assert last_stone_weight([2, 7, 4, 1, 8, 1]) == 1
```

### Topological sort for prerequisite order

Each edge points from a prerequisite to a dependent course. Kahn's algorithm queues courses with zero remaining prerequisites. If the queue empties before every course has been scheduled, there is a cycle. Time is `O(n + m)` and extra space is `O(n)`.

```python
from collections import deque


def course_order(graph):
    indegree = dict.fromkeys(graph, 0)
    for neighbors in graph.values():
        for neighbor in neighbors:
            indegree[neighbor] = indegree.get(neighbor, 0) + 1

    queue = deque(course for course in indegree if indegree[course] == 0)
    order = []

    while queue:
        course = queue.popleft()
        order.append(course)

        for neighbor in graph.get(course, []):
            indegree[neighbor] -= 1
            if indegree[neighbor] == 0:
                queue.append(neighbor)

    return order if len(order) == len(indegree) else None


prerequisites = {"intro": ["graphs"], "graphs": ["algorithms"]}
assert course_order(prerequisites) == ["intro", "graphs", "algorithms"]
assert course_order({"A": ["B"], "B": ["A"]}) is None
```

### Dijkstra's algorithm for a shortest weighted path

Use adjacency lists of `(neighbor, weight)` pairs with string vertex labels and non-negative weights. A min-heap pops the lowest known distance first. Skip an entry if you've already found a cheaper route to its vertex. Return the total distance and the path from `build_path` above, or `None` if the goal is unreachable.

```python
from heapq import heappop, heappush


def dijkstra(graph, start, goal):
    heap = [(0, start)]
    distance = {start: 0}
    parent = {start: start}

    while heap:
        cost, node = heappop(heap)
        if cost != distance[node]:
            continue
        if node == goal:
            return cost, build_path(parent, start, goal)

        for neighbor, weight in graph.get(node, []):
            new_cost = cost + weight
            if new_cost < distance.get(neighbor, float("inf")):
                distance[neighbor] = new_cost
                parent[neighbor] = node
                heappush(heap, (new_cost, neighbor))

    return None


weighted_graph = {"A": [("B", 5), ("C", 1)], "C": [("B", 2)]}
assert dijkstra(weighted_graph, "A", "B") == (3, ["A", "C", "B"])
```

For a simple graph, time is `O((n + m) log n)`. Extra space is `O(n + m)` because the heap can hold old entries alongside improved ones.
