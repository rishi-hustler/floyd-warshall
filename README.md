# Floyd–Warshall Algorithm (Java)

## 📌 Overview

The **Floyd–Warshall Algorithm** is a **dynamic programming algorithm** used to find the **shortest paths between all pairs of vertices** in a weighted graph.

It works with:

* Positive edge weights
* Negative edge weights (no negative cycles)

---

## 🚀 Algorithm Used

**Dynamic Programming**

### Core Idea:

For every pair of vertices `(i, j)`, check whether going through an intermediate vertex `k` provides a shorter path:

```
dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])
```

---

## 🧮 Time and Space Complexity

* **Time Complexity:** `O(V³)`
* **Space Complexity:** `O(V²)`

⚠️ Best suited for **small to medium-sized graphs**.

---

## 🛠️ Requirements

* Java 8 or later
* Any Java IDE or terminal

---

## 📂 Project Structure

```
FloydWarshall.java
README.md
```

---

## ▶️ How to Run

1. Compile the program:

   ```bash
   javac FloydWarshall.java
   ```
2. Run the program:

   ```bash
   java FloydWarshall
   ```

---

## ⌨️ Sample Input

```
Enter number of vertices: 4
Enter adjacency matrix (use 99999 for no edge):
0 5 99999 10
99999 0 3 99999
99999 99999 0 1
99999 99999 99999 0
```

---

## ✅ Sample Output

```
All-Pairs Shortest Path Matrix:
0 5 8 9
INF 0 3 4
INF INF 0 1
INF INF INF 0
```

---

## 🧠 Key Concepts

* Dynamic Programming
* All-Pairs Shortest Path
* Graph Theory
* Matrix-Based Algorithms

---

## 🔧 Customization Ideas

* Detect negative cycles
* Print intermediate matrices
* Reconstruct actual paths
* Compare with Bellman–Ford and Dijkstra

---

## 📚 Applications

* Network routing
* Traffic optimization
* Graph analysis
* Transitive closure problems

---

## 📝 License

Free to use for academic, learning, and interview preparation.
