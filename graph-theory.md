### Types of Graphs
- **Undirected** graph
  - edges have no orientation
  - `(u, v)` : an edge between vertex `u` and `v`
- **Directed** graph (digraph)
  - edges have orientation
  - `(u, v)` : an edge from vertex `u` to `v`
- **Weighted** graph
  - edge can contain certain weight
  - both directed and undirected graphs can be weighted
  - `(u, v, w)` : an edge from vertex `u` to `v` with weight `w`
- Some Special Graphs
  - Tree - an undirected graph with no cycles
    - even a list is a tree
  - Rooted tree
    - a tree with a designated root node where every edge either points away from root node or 
     towards the root node
    - edges away from root node - arborescence(out-tree)
    - edges towards from root node - anti-arborescence(in-tree)
  - Directed Acyclic Graphs
    - directed graphs with no cycles
  - Bipartite Graph
    - whose vertices can be split into two independent groups `U`, `V` such that every edge connects between `U` and `V` 
  - Complete Graph
    - there is a unique edge between every pair of vertices
    - represented as **K<sub>n</sub>**

---

### Representing Graphs
- [Adjacency Matrix](https://en.wikipedia.org/wiki/Adjacency_matrix)
  - space efficient for dense graph - **O(V<sup>2</sup>)** space complexity
  - **O(1)** time complexity for a edge weight lookup
  - **O(V<sup>2</sup>)** time complexity to iterate over all nodes
- [Adjacency List](https://en.wikipedia.org/wiki/Adjacency_list)
  - **O(E)** time complexity for a edge weight lookup
- Edge List
  - unordered list  of edges
  - `[(u, v, w), ...]`
  - rarely used


---

### Common Graph Theory Problems
- Shortest path problem
  - Given a weighted graph, find the  shortest path of edges from node A to node B
  - Algorithms: BFS(unweighted graph), Dijkstra's, Bellman-Ford, Floyd-Warshall, A*, and many more
- ProblemName
  - Description
  - Algorithms: 
- ProblemName
  - Description
  - Algorithms: 
- ProblemName
  - Description
  - Algorithms: 
- ProblemName
  - Description
  - Algorithms: 
- ProblemName
  - Description
  - Algorithms: 
- ProblemName
  - Description
  - Algorithms: 
- ProblemName
  - Description
  - Algorithms: 


