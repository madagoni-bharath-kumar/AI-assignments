# Pathfinding Algorithms: Best-First Search vs A* Search

This project implements two classical pathfinding algorithms:

1. **Greedy Best-First Search (GBFS)**
2. **A* Search**

---

## 🔹 Best-First Search (Greedy)
- **Evaluation function:**  
        f(n) = h(n) 
where `h(n)` is the heuristic.

- **How it works:**  
  - Always expands the node that appears closest to the goal based only on the heuristic.  
  - Very fast but may get stuck in dead ends or take longer routes.

  - Simple and efficient.  
  - Often finds a path quickly.
  - Not guaranteed to find the shortest path.  
  - May fail if heuristic is misleading.  

---

## 🔹 A* Search
- **Evaluation function:**  
        f(n) = g(n) + h(n)
  where  
  - `g(n)` = actual cost from start to `n`  
  - `h(n)` = estimated cost from `n` to goal  

- **How it works:**  
  - Balances between the actual cost so far and the estimated future cost.  
  - Ensures that both past effort (`g`) and future guess (`h`) are considered.  

  - Complete (will find a path if one exists).  
  - Optimal (guarantees the shortest path if `h` is admissible).  
  - Can be slower than Greedy Best-First Search.  
  - Needs more memory to store costs.  

---