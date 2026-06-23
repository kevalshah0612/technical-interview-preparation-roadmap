# Graphs

Graph problems are usually about connectivity, traversal, shortest path, ordering, or cycle detection. The key is to identify the graph model before coding.

## Core Patterns

| Problem Type | Approach | Examples |
|---|---|---|
| Count components | DFS or BFS | Number of Islands, Number of Connected Components |
| Shortest path in unweighted graph | BFS | Word Ladder, Shortest Path in Binary Matrix |
| Grid traversal | DFS or BFS with directions | Flood Fill, Max Area of Island |
| Cycle detection | DFS state or Union-Find | Course Schedule, Graph Valid Tree |
| Ordering with prerequisites | Topological sort | Course Schedule II, Alien Dictionary |
| Dynamic connectivity | Union-Find | Redundant Connection, Accounts Merge |
| Weighted shortest path | Dijkstra or heap BFS | Network Delay Time, Path With Maximum Probability |

## Direction Templates

Four-direction grid movement:

```python
directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]
```

Eight-direction grid movement:

```python
directions = [
    (-1, -1), (-1, 0), (-1, 1),
    (0, -1),           (0, 1),
    (1, -1),  (1, 0),  (1, 1),
]
```

## Study Progression

### Level 1: DFS and BFS Basics

- Number of Islands
- Max Area of Island
- Flood Fill
- Island Perimeter
- Find if Path Exists in Graph

### Level 2: Grid and Multi-Source BFS

- Rotting Oranges
- Shortest Path in Binary Matrix
- Walls and Gates
- Surrounded Regions
- Pacific Atlantic Water Flow

### Level 3: Graph Representation

- Clone Graph
- Graph Valid Tree
- Number of Connected Components
- All Paths From Source to Target

### Level 4: Topological Sort

- Course Schedule
- Course Schedule II
- Alien Dictionary

### Level 5: Union-Find and Advanced Paths

- Redundant Connection
- Accounts Merge
- Min Cost to Connect All Points
- Network Delay Time
- Cheapest Flights Within K Stops
- Word Ladder

## Interview Notes

- Ask if the graph is directed or undirected.
- Ask if edges are weighted.
- Ask whether grid connectivity is 4-directional or 8-directional.
- Use BFS for minimum number of steps in unweighted graphs.
- Use Union-Find for connectivity and cycle checks when you do not need the actual path.

## Mastery Checklist

- [ ] Can write DFS with a visited set.
- [ ] Can write BFS with a queue.
- [ ] Can handle 4-direction and 8-direction grids.
- [ ] Can write Union-Find with path compression.
- [ ] Can explain topological sort and detect directed cycles.

