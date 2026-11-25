# Graphs II: Bellman-Ford and Minimum Spanning Trees

> Preliminary exercise set (version 0.1). All problems are from LeetCode.
> Solutions are hidden in collapsible blocks: **read the theory, then try each problem on your own first**.
> Solutions are in C#. This set assumes you already did [`graph_exercises.md`](graph_exercises.md) (BFS, DFS and Dijkstra).

## Reading material

| Topic | Reading |
|---|---|
| Bellman-Ford | [GeeksforGeeks – Bellman-Ford Algorithm](https://www.geeksforgeeks.org/bellman-ford-algorithm-dp-23/) |
| Disjoint Set Union (Union-Find) | [GeeksforGeeks – Introduction to Disjoint Set (Union-Find)](https://www.geeksforgeeks.org/introduction-to-disjoint-set-data-structure-or-union-find-algorithm/) |
| Kruskal's algorithm | [GeeksforGeeks – Kruskal's Minimum Spanning Tree Algorithm](https://www.geeksforgeeks.org/kruskals-minimum-spanning-tree-algorithm-greedy-algo-2/) |
| Prim's algorithm | [GeeksforGeeks – Prim's Algorithm for MST](https://www.geeksforgeeks.org/prims-minimum-spanning-tree-mst-greedy-algo-5/) |
| Shortest paths (book chapter, more formal) | [Competitive Programmer's Handbook, ch. 13 (p. 127)](https://usaco.guide/CPH.pdf#page=127) |

---

## Contents

### Part 1 — Bellman-Ford
| # | Problem | Difficulty | Key idea |
|---|---|---|---|
| 1 | [743. Network Delay Time](https://leetcode.com/problems/network-delay-time/) | Medium | Same problem as before, now with Bellman-Ford |
| 2 | [787. Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | Medium | Bellman-Ford limited to K + 1 iterations |
| 3 | [1334. Find the City With the Smallest Number of Neighbors at a Threshold Distance](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) | Medium | Bellman-Ford from every node |

### Part 2 — Union-Find and Minimum Spanning Trees
| # | Problem | Difficulty | Key idea |
|---|---|---|---|
| 4 | [684. Redundant Connection](https://leetcode.com/problems/redundant-connection/) | Medium | Union-Find: detect the edge that closes a cycle |
| 5 | [1319. Number of Operations to Make Network Connected](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) | Medium | Union-Find: count components |
| 6 | [1584. Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/) | Medium | Classic MST (Kruskal and Prim) |
| 7 | [1489. Find Critical and Pseudo-Critical Edges in MST](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/) | Hard | Challenge: run Kruskal removing / forcing edges |

---

# Theory 1 — Bellman-Ford

## The problem it solves

Same as Dijkstra: shortest distance from one **source** to every other node. The difference is that Bellman-Ford **also works with negative edge weights**, and it can tell you if the graph has a **negative cycle** (a cycle whose total weight is negative, where the "shortest path" doesn't exist because you could loop forever and keep lowering the cost).

Why doesn't Dijkstra work with negative weights? Dijkstra assumes that once a node comes out of the priority queue, its distance is final. A negative edge found later could still make that distance smaller, so that assumption breaks.

## Relaxation

Both algorithms are built on the same basic operation. **Relaxing** an edge $u \to v$ with weight $w$ means:

$$
\text{if } \; dist[u] + w < dist[v] \;\text{ then }\; dist[v] = dist[u] + w
$$

"Can I reach $v$ more cheaply by going through $u$?"

## The algorithm

1. $dist[source] = 0$, and $dist[x] = \infty$ for every other node.
2. Repeat $V - 1$ times: **relax every edge** of the graph.
3. (Optional) Relax every edge **one more time**. If any distance still improves, there is a negative cycle reachable from the source.

## Why $V - 1$ iterations?

If there are no negative cycles, a shortest path never repeats a node (repeating would mean going around a cycle with non-negative weight, which doesn't help). So a shortest path visits at most $V$ nodes, which means it has at most $V - 1$ edges.

Key invariant: **after iteration $i$, $dist[x]$ is at most the cost of the best path to $x$ that uses at most $i$ edges.** In each iteration, the shortest paths "grow" by at least one more edge. After $V - 1$ iterations, all shortest paths are covered.

This invariant is also why Bellman-Ford solves problems like "shortest path using at most K edges" (exercise 2).

## Negative cycle detection

After $V - 1$ iterations all distances should be final. If an edge can **still** be relaxed on iteration $V$, the only explanation is a negative cycle: you can keep going around it and the cost keeps going down.

## Small optimization

If a whole iteration ends without changing any distance, nothing will change in later iterations either, so you can stop early.

## Complexity and comparison

| | Dijkstra | Bellman-Ford |
|---|---|---|
| Negative weights | ❌ | ✅ |
| Detects negative cycles | ❌ | ✅ |
| Time | $O((V + E)\log V)$ | $O(V \cdot E)$ |
| Needs | adjacency list + priority queue | just a list of edges |

> ⚠️ **Undirected graphs with negative weights:** an undirected edge with negative weight is already a negative cycle by itself ($u \to v \to u$). Bellman-Ford on undirected graphs only makes sense with non-negative weights.

## Template

```csharp
// edges[i] = { u, v, w } (directed edge u -> v with weight w)
const int INF = int.MaxValue;

int[] dist = new int[n];
Array.Fill(dist, INF);
dist[source] = 0;

// Step 2: V - 1 rounds of relaxing every edge
for (int i = 0; i < n - 1; i++) {
    bool changed = false;

    foreach (int[] e in edges) {
        int u = e[0], v = e[1], w = e[2];

        // dist[u] != INF avoids overflow (INF + w)
        if (dist[u] != INF && dist[u] + w < dist[v]) {
            dist[v] = dist[u] + w;
            changed = true;
        }
    }

    // Nothing changed: distances are already final
    if (!changed) break;
}

// Step 3: one more round to detect a negative cycle
bool hasNegativeCycle = false;
foreach (int[] e in edges) {
    int u = e[0], v = e[1], w = e[2];
    if (dist[u] != INF && dist[u] + w < dist[v]) {
        hasNegativeCycle = true;
        break;
    }
}
```

---

# Part 1 — Bellman-Ford exercises

## 1. Network Delay Time (743) — Medium

**Summary:** `n` nodes (numbered 1..n) and directed edges `times[i] = [u, v, w]`. A signal is sent from `k`. How long until it reaches **all** nodes? `-1` if some node never gets it.

**Hint:** you already solved this with Dijkstra. Solve it again with Bellman-Ford and compare: notice you don't need to build an adjacency list, the input is already a list of edges.

<details>
<summary>Solution</summary>

**Idea:** run Bellman-Ford from `k` directly over `times`. The answer is the largest distance, or `-1` if some node stayed at infinity. All weights are positive, so there's no need to check for negative cycles.

**Complexity:** $O(V \cdot E)$.

```csharp
public class Solution {
    public int NetworkDelayTime(int[][] times, int n, int k) {
        const int INF = int.MaxValue;

        // Nodes go from 1 to n, so we use size n + 1
        int[] dist = new int[n + 1];
        Array.Fill(dist, INF);
        dist[k] = 0;

        // V - 1 rounds of relaxation
        for (int i = 0; i < n - 1; i++) {
            bool changed = false;

            foreach (int[] t in times) {
                int u = t[0], v = t[1], w = t[2];

                if (dist[u] != INF && dist[u] + w < dist[v]) {
                    dist[v] = dist[u] + w;
                    changed = true;
                }
            }

            if (!changed) break; // early stop
        }

        // The answer is the node that takes the longest to reach
        int answer = 0;
        for (int i = 1; i <= n; i++) {
            if (dist[i] == INF) return -1; // unreachable node
            answer = Math.Max(answer, dist[i]);
        }
        return answer;
    }
}
```
</details>

---

## 2. Cheapest Flights Within K Stops (787) — Medium

**Summary:** `n` cities, directed flights `flights[i] = [from, to, price]`. Find the cheapest price from `src` to `dst` using **at most `k` stops** (that is, at most `k + 1` flights). `-1` if impossible.

**Hint:** regular Dijkstra doesn't respect the stop limit. Remember the Bellman-Ford invariant: after iteration $i$, you have the best paths of **at most $i$ edges**.

<details>
<summary>Solution</summary>

**Idea:** Bellman-Ford with exactly `k + 1` iterations. Important detail: in each iteration, relax using a **copy** of the distances from the previous iteration. Without the copy, a single iteration could chain several flights together (relax $a \to b$ and then immediately $b \to c$ using the new value), and the path would go over the limit.

**Complexity:** $O(k \cdot E)$.

```csharp
public class Solution {
    public int FindCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
        const int INF = int.MaxValue;

        int[] dist = new int[n];
        Array.Fill(dist, INF);
        dist[src] = 0;

        // k stops = k + 1 flights = k + 1 iterations
        for (int i = 0; i <= k; i++) {
            int[] next = (int[])dist.Clone(); // copy of the previous iteration

            foreach (int[] flight in flights) {
                int u = flight[0];
                int v = flight[1];
                int price = flight[2];

                // Read only from dist (old values), write only to next
                if (dist[u] != INF && dist[u] + price < next[v]) {
                    next[v] = dist[u] + price;
                }
            }

            dist = next;
        }

        if (dist[dst] == INF) return -1;
        return dist[dst];
    }
}
```
</details>

---

## 3. Find the City With the Smallest Number of Neighbors at a Threshold Distance (1334) — Medium

**Summary:** `n` cities and **undirected** weighted edges `edges[i] = [u, v, w]`. For each city, count how many other cities can be reached with distance `≤ distanceThreshold`. Return the city with the **smallest** count; on ties, return the one with the **largest index**.

**Hint:** you need the distances from **every** city, so run Bellman-Ford once per city. The graph is undirected: each edge can be relaxed in both directions. (The usual solution for "all pairs" is Floyd-Warshall, but we haven't covered it yet.)

<details>
<summary>Solution</summary>

**Idea:**
1. Write a function that runs Bellman-Ford from one city, relaxing every edge in both directions.
2. For each city, count the cities with `dist <= distanceThreshold` (excluding itself).
3. Go through the cities in increasing order and use `<=` when comparing. That way, on a tie, the city with the larger index wins.

Weights are positive, so using Bellman-Ford on an undirected graph is safe here.

**Complexity:** $O(V \cdot V \cdot E)$. With $n \le 100$ that's fine.

```csharp
public class Solution {
    private const int INF = int.MaxValue;

    // Bellman-Ford from 'source' on an undirected graph
    private int[] BellmanFord(int n, int[][] edges, int source) {
        int[] dist = new int[n];
        Array.Fill(dist, INF);
        dist[source] = 0;

        for (int i = 0; i < n - 1; i++) {
            bool changed = false;

            foreach (int[] e in edges) {
                int u = e[0], v = e[1], w = e[2];

                // Undirected edge: try u -> v ...
                if (dist[u] != INF && dist[u] + w < dist[v]) {
                    dist[v] = dist[u] + w;
                    changed = true;
                }
                // ... and v -> u
                if (dist[v] != INF && dist[v] + w < dist[u]) {
                    dist[u] = dist[v] + w;
                    changed = true;
                }
            }

            if (!changed) break;
        }
        return dist;
    }

    public int FindTheCity(int n, int[][] edges, int distanceThreshold) {
        int bestCity = -1;
        int bestCount = INF;

        for (int city = 0; city < n; city++) {
            int[] dist = BellmanFord(n, edges, city);

            // Count reachable cities within the threshold (not counting itself)
            int count = 0;
            for (int other = 0; other < n; other++) {
                if (other != city && dist[other] <= distanceThreshold) {
                    count++;
                }
            }

            // '<=' so that on a tie the larger index wins
            if (count <= bestCount) {
                bestCount = count;
                bestCity = city;
            }
        }
        return bestCity;
    }
}
```
</details>

---

# Theory 2 — Union-Find (Disjoint Set Union)

Kruskal's algorithm needs to answer this question very fast, many times: **"are nodes `a` and `b` already connected?"** The data structure for that is **Union-Find** (also called DSU).

## Idea

We keep a collection of **disjoint sets** (no element belongs to two sets). Each set is stored as a tree, and the **root** of the tree is the set's **representative**.

- `parent[x]`: the parent of `x` in its tree. If `parent[x] == x`, then `x` is a root.
- **`Find(x)`**: go up from `x` until reaching the root. Two elements are in the same set if and only if `Find(a) == Find(b)`.
- **`Union(a, b)`**: find both roots; if they're different, hang one root under the other.

## Optimizations

Without optimizations, a tree can turn into a long chain and `Find` costs $O(n)$. Two tricks fix this:

1. **Path compression:** during `Find(x)`, make every node on the path point **directly** to the root. The next search from any of them takes one step.
2. **Union by size:** when joining, hang the **smaller** tree under the **bigger** one. This keeps trees short.

With both, each operation costs $O(\alpha(n))$, where $\alpha$ is the inverse Ackermann function. In practice $\alpha(n) \le 4$ for any realistic $n$, so it's **almost constant**.

## Template

On LeetCode you can paste this class below `Solution` in the same file.

```csharp
public class DSU {
    private int[] parent;
    private int[] size;

    public DSU(int n) {
        parent = new int[n];
        size = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i; // each element starts as its own set
            size[i] = 1;
        }
    }

    // Returns the root (representative) of x's set
    public int Find(int x) {
        if (parent[x] != x) {
            parent[x] = Find(parent[x]); // path compression
        }
        return parent[x];
    }

    // Joins the sets of a and b. Returns false if they were already together.
    public bool Union(int a, int b) {
        int rootA = Find(a);
        int rootB = Find(b);

        if (rootA == rootB) return false; // same set already

        // Union by size: rootA must be the bigger tree
        if (size[rootA] < size[rootB]) {
            int temp = rootA;
            rootA = rootB;
            rootB = temp;
        }

        parent[rootB] = rootA;      // hang the smaller tree under the bigger one
        size[rootA] += size[rootB];
        return true;
    }
}
```

---

# Theory 3 — Minimum Spanning Trees (MST)

## Definitions

Let $G$ be a **connected, undirected, weighted** graph with $V$ nodes.

- A **spanning tree** of $G$ is a subset of its edges that connects **all** the nodes and has **no cycles**. It always has exactly $V - 1$ edges.
- A **minimum spanning tree (MST)** is a spanning tree whose **total weight** (sum of its edges) is as small as possible. There can be more than one MST with the same weight.

Typical use: connecting points (cities, computers, houses) with cable, roads or pipes at minimum total cost.

> Careful: an MST **is not** the same as shortest paths. The MST minimizes the total cost of the network, not the distance between two specific nodes.

## Why do greedy algorithms work here? (Cut property)

Split the nodes into two groups in any way (that's called a **cut**). Among all edges that cross from one group to the other, **the lightest one belongs to some MST**.

Intuition: the MST must cross the cut with at least one edge to stay connected. If it used a heavier edge, you could swap it for the lightest one and the total would not get worse.

Both Kruskal and Prim are just two different ways of repeatedly choosing "the lightest edge across some cut".

## Kruskal's algorithm

Thinks in terms of **edges**.

1. Sort all edges by weight, from lightest to heaviest.
2. Go through them in order. For each edge $(u, v)$:
   - If $u$ and $v$ are **already connected** (same set in Union-Find), skip it: it would close a cycle.
   - If not, add it to the MST and join their sets.
3. Stop when you have $V - 1$ edges.

**Complexity:** $O(E \log E)$, dominated by the sort. Union-Find is almost free.

## Prim's algorithm

Thinks in terms of **nodes**. It looks a lot like Dijkstra.

1. Start the tree with any node.
2. Repeat: among all edges that go from a node **inside** the tree to a node **outside**, take the lightest one and add that outside node to the tree.
3. Stop when all nodes are in the tree.

To pick the lightest edge quickly, keep `minCost[x]` = cheapest edge that connects `x` to the current tree.

**Difference with Dijkstra:** in Dijkstra the value of a node is the **total distance from the source**; in Prim it's only **the weight of the single edge** that connects it to the tree.

**Complexity:** $O(E \log V)$ with a priority queue, or $O(V^2)$ with a simple array (better when the graph is dense, i.e. almost every pair of nodes is connected).

## Which one to use?

- Graph given as a **list of edges**, or not very dense → **Kruskal**.
- **Dense** graph (like "every point connects to every point") → **Prim with an array, $O(V^2)$**.

---

# Part 2 — Union-Find and MST exercises

## 4. Redundant Connection (684) — Medium

**Summary:** a tree with `n` nodes (numbered 1..n) had **one extra edge** added, so now it has exactly one cycle. Given the edges in order, return the edge that can be removed so the graph becomes a tree again. If there are several answers, return the one that appears **last** in the input.

**Hint:** add the edges one by one with Union-Find. The first edge whose two endpoints are **already connected** is the one that closes the cycle.

<details>
<summary>Solution</summary>

**Idea:** this is the "cycle check" step of Kruskal by itself. `Union` returns `false` when both nodes were already in the same set, and that edge is the answer. Since we process edges in input order, the edge we find is the last edge of the cycle to appear, which is exactly what the problem asks for.

**Complexity:** $O(n \cdot \alpha(n))$.

```csharp
public class Solution {
    public int[] FindRedundantConnection(int[][] edges) {
        int n = edges.Length;     // a tree with n nodes + 1 extra edge has n edges
        DSU dsu = new DSU(n + 1); // nodes go from 1 to n

        foreach (int[] e in edges) {
            // If they were already connected, this edge closes the cycle
            if (!dsu.Union(e[0], e[1])) {
                return e;
            }
        }
        return new int[0]; // never happens with valid input
    }
}

// Paste the DSU class from the template here
```
</details>

---

## 5. Number of Operations to Make Network Connected (1319) — Medium

**Summary:** `n` computers and a list of cables `connections[i] = [a, b]`. In one operation you can remove a cable and plug it between any two computers. What's the minimum number of operations to connect all computers? `-1` if impossible.

**Hint:** two questions. (1) Are there enough cables at all? Connecting $n$ computers needs at least $n - 1$. (2) If there are, how many separate groups (components) are there, and how many cables are needed to join them?

<details>
<summary>Solution</summary>

**Idea:**
1. If there are fewer than $n - 1$ cables, it's impossible: return `-1`.
2. Otherwise there are always enough "spare" cables (ones that close cycles) to move. Count the components with Union-Find: start with $n$ components, and every successful `Union` reduces the count by one.
3. To join $c$ components you need $c - 1$ cables.

**Complexity:** $O((n + E) \cdot \alpha(n))$.

```csharp
public class Solution {
    public int MakeConnected(int n, int[][] connections) {
        // Step 1: not enough cables
        if (connections.Length < n - 1) return -1;

        // Step 2: count components
        DSU dsu = new DSU(n);
        int components = n; // at first, every computer is alone

        foreach (int[] c in connections) {
            if (dsu.Union(c[0], c[1])) {
                components--; // two groups became one
            }
        }

        // Step 3: c components need c - 1 cables to be joined
        return components - 1;
    }
}

// Paste the DSU class from the template here
```
</details>

---

## 6. Min Cost to Connect All Points (1584) — Medium

**Summary:** a list of points `points[i] = [x, y]` on a plane. The cost of connecting two points is their **Manhattan distance**: $|x_i - x_j| + |y_i - y_j|$. Return the minimum cost to connect all points.

**Hint:** it's an MST where **every pair** of points is a possible edge. Try it with Kruskal first, then with Prim, and compare.

<details>
<summary>Solution A — Kruskal</summary>

**Idea:**
1. Build every possible edge $(i, j)$ with $i < j$ and its Manhattan distance.
2. Sort the edges by cost.
3. Add edges with Union-Find until there are $n - 1$ of them.

**Complexity:** there are $E = \frac{n(n-1)}{2}$ edges, so $O(n^2 \log n)$. With $n \le 1000$ that's about 500,000 edges: it passes.

```csharp
public class Solution {
    public int MinCostConnectPoints(int[][] points) {
        int n = points.Length;

        // Step 1: every possible edge
        List<(int cost, int a, int b)> edges = new List<(int cost, int a, int b)>();
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                int cost = Math.Abs(points[i][0] - points[j][0])
                         + Math.Abs(points[i][1] - points[j][1]);
                edges.Add((cost, i, j));
            }
        }

        // Step 2: sort edges from cheapest to most expensive
        edges.Sort((e1, e2) => e1.cost.CompareTo(e2.cost));

        // Step 3: Kruskal
        DSU dsu = new DSU(n);
        int total = 0;
        int used = 0;

        foreach (var (cost, a, b) in edges) {
            // Only add the edge if it doesn't close a cycle
            if (dsu.Union(a, b)) {
                total += cost;
                used++;
                if (used == n - 1) break; // the tree is complete
            }
        }
        return total;
    }
}

// Paste the DSU class from the template here
```
</details>

<details>
<summary>Solution B — Prim with an array (faster here)</summary>

**Idea:** the graph is **complete** (every point connects to every point), so it's very dense. Prim with a plain array avoids building and sorting all the edges.

- `inTree[i]`: whether point `i` is already in the tree.
- `minCost[i]`: cheapest cost to connect `i` to the current tree.

In each round, pick the point outside the tree with the smallest `minCost`, add it, and update the `minCost` of the rest using that new point.

**Complexity:** $O(n^2)$ time and only $O(n)$ memory.

```csharp
public class Solution {
    public int MinCostConnectPoints(int[][] points) {
        int n = points.Length;

        bool[] inTree = new bool[n];
        int[] minCost = new int[n];
        Array.Fill(minCost, int.MaxValue);
        minCost[0] = 0; // start the tree at point 0

        int total = 0;

        // Each round adds one point to the tree
        for (int round = 0; round < n; round++) {

            // Step 1: find the closest point that is not in the tree yet
            int best = -1;
            for (int i = 0; i < n; i++) {
                if (!inTree[i] && (best == -1 || minCost[i] < minCost[best])) {
                    best = i;
                }
            }

            // Step 2: add it to the tree
            inTree[best] = true;
            total += minCost[best];

            // Step 3: update the cost of the other points using the new one
            for (int i = 0; i < n; i++) {
                if (inTree[i]) continue;

                int cost = Math.Abs(points[best][0] - points[i][0])
                         + Math.Abs(points[best][1] - points[i][1]);

                if (cost < minCost[i]) {
                    minCost[i] = cost;
                }
            }
        }
        return total;
    }
}
```
</details>

---

## 7. Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree (1489) — Hard (challenge)

**Summary:** a connected undirected weighted graph with `n` nodes and edges `edges[i] = [a, b, weight]`. Classify the edges (by their **index** `i`):

- **Critical:** it appears in **every** MST. If you remove it, the MST weight goes up (or the graph can't be connected anymore).
- **Pseudo-critical:** it appears in **some** MSTs, but not all.

Return `[critical, pseudoCritical]`.

**Hint:** compute the normal MST weight first. Then, for each edge, run Kruskal two more times: once **without** that edge, and once **forcing** that edge into the tree before any other.

<details>
<summary>Solution</summary>

**Idea:**
1. Sort the edge **indices** by weight (we need to keep the original indices for the answer).
2. `baseWeight` = normal MST weight.
3. For each edge `i`:
   - Kruskal **skipping** `i`. If the weight is larger than `baseWeight` (or the graph doesn't connect), the edge is **critical**.
   - If not, Kruskal **forcing** `i` first. If the weight is still equal to `baseWeight`, the edge appears in some MST but isn't required: it's **pseudo-critical**.
   - If forcing it makes the weight larger, it isn't in any MST: it goes in neither list.

**Complexity:** $O(E \log E + E^2 \cdot \alpha(V))$. With $E \le 200$ that's fine.

```csharp
public class Solution {
    // Kruskal with options:
    //   skip  = index of an edge to ignore (-1 = none)
    //   force = index of an edge to add before everything else (-1 = none)
    // Returns the MST weight, or int.MaxValue if the graph doesn't get connected.
    private int MstWeight(int n, int[][] edges, int[] order, int skip, int force) {
        DSU dsu = new DSU(n);
        int weight = 0;
        int used = 0;

        // Add the forced edge first
        if (force != -1) {
            dsu.Union(edges[force][0], edges[force][1]);
            weight += edges[force][2];
            used++;
        }

        // Normal Kruskal over the edges sorted by weight
        foreach (int idx in order) {
            if (idx == skip) continue;

            if (dsu.Union(edges[idx][0], edges[idx][1])) {
                weight += edges[idx][2];
                used++;
            }
        }

        // If we couldn't get n - 1 edges, the graph is not connected
        if (used != n - 1) return int.MaxValue;
        return weight;
    }

    public IList<IList<int>> FindCriticalAndPseudoCriticalEdges(int n, int[][] edges) {
        int m = edges.Length;

        // Step 1: sort indices (not edges) by weight, to keep original indices
        int[] order = new int[m];
        for (int i = 0; i < m; i++) order[i] = i;
        Array.Sort(order, (a, b) => edges[a][2].CompareTo(edges[b][2]));

        // Step 2: weight of a normal MST
        int baseWeight = MstWeight(n, edges, order, -1, -1);

        List<int> critical = new List<int>();
        List<int> pseudoCritical = new List<int>();

        // Step 3: classify each edge
        for (int i = 0; i < m; i++) {
            // Without edge i the MST gets worse -> it's needed in every MST
            int without = MstWeight(n, edges, order, i, -1);
            if (without > baseWeight) {
                critical.Add(i);
                continue;
            }

            // Forcing edge i still gives an MST -> it appears in some MST
            int with = MstWeight(n, edges, order, -1, i);
            if (with == baseWeight) {
                pseudoCritical.Add(i);
            }
        }

        return new List<IList<int>> { critical, pseudoCritical };
    }
}

// Paste the DSU class from the template here
```
</details>

---

## To do in future versions (ideas)

- Topological sort (e.g. 207. Course Schedule)
- 0-1 BFS (e.g. 2290. Minimum Obstacle Removal to Reach Corner)
- Floyd-Warshall (all pairs) — exercise 3 can be solved again with it
- A negative cycle detection problem (not on free LeetCode; maybe CSES "Cycle Finding")
- Path reconstruction (not just the distance)
