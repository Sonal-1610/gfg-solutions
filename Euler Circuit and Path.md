## 01. Euler Circuit and Path

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/euler-circuit-and-path/1)

### Problem Description

**Task:** An Eulerian Path is a path in a graph that visits every edge exactly once. An Eulerian Circuit is an Eulerian Path that starts and ends at the same vertex.Given an undirected graph represented by an adjacency list adj[][], where adj[i] contains all vertices connected to vertex i by an edge, determine whether the graph contains an Eulerian Path or an Eulerian Circuit.Return 2 if the graph contains an Eulerian Circuit.Return 1 if the graph contains an Eulerian Path but not an Eulerian Circuit.Return 0 if the graph contains neither.ExamplesInput: adj[][] = [[1, 2], [0, 2], [0, 1]]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Following is an eulerian path in the mentioned graph: 1 - > 0 - > 2

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (3)

#### Solution 1 (C++)

- **Submitted:** 2026-12-16 22:27:05
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:

    void dfs(int u, vector<vector<int>>& adj, vector<bool>& visited) {

        visited[u] = true;

        for (int& v : adj[u]) {

            if (!visited[v]) {
                dfs(v, adj, visited);
            }
        }
    }
    bool isConnected(int V, vector<vector<int>>& adj) {


        int nonZeroDegree_edge = -1;

        for (int i = 0; i < V; i++) {

            if (adj[i].size() > 0) {
                nonZeroDegree_edge = i;
                break;
            }
        }

        if (nonZeroDegree_edge == -1) {
            return true;
        }

        vector<bool> visited(V, false);
        dfs(nonZeroDegree_edge, adj, visited);

        for (int i = 0; i < V; i++) {

            if (adj[i].size() > 0 && visited[i] == false) {
                return false;
            }
        }

        return true;
    }
    int isEulerCircuit(vector<vector<int>>& adj) {
        // code here

        int V = adj.size();

        if (isConnected(V, adj) == false) {
            return 0;
        }

        int oddCount = 0;

        for (int u = 0; u < V; u++) {

           if (adj[u].size() % 2 != 0) {
               oddCount++;
           }
        }

        if (oddCount > 2) {
            return 0;
        }

        if (oddCount == 2) {
            return 1;
        }

        return 2;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-16 22:26:18
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:

    void dfs(int u, vector<vector<int>>& adj, vector<bool>& visited) {

        visited[u] = true;

        for (int& v : adj[u]) {

            if (!visited[v]) {
                dfs(v, adj, visited);
            }
        }
    }
    bool isConnected(int V, vector<vector<int>>& adj) {


        int nonZeroDegree_edge = -1;

        for (int i = 0; i < V; i++) {

            if (adj[i].size() > 0) {
                nonZeroDegree_edge = i;
                break;
            }
        }

        if (nonZeroDegree_edge == -1) {
            return true;
        }

        vector<bool> visited(V, false);
        dfs(nonZeroDegree_edge, adj, visited);

        for (int i = 0; i < V; i++) {

            if (adj[i].size() > 0 && visited[i] == false) {
                return false;
            }
        }

        return true;
    }
    int isEulerCircuit(vector<vector<int>>& adj) {
        // code here

        int V = adj.size();

        if (isConnected(V, adj) == false) {
            return 0;
        }

        int oddCount = 0;

        for (int u = 0; u < V; u++) {

           if (adj[u].size() % 2 != 0) {
               oddCount++;
           }
        }

        if (oddCount > 2) {
            return 0;
        }

        if (oddCount == 2) {
            return 1;
        }

        return 2;
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2026-12-16 22:26:14
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:

    void dfs(int u, vector<vector<int>>& adj, vector<bool>& visited) {

        visited[u] = true;

        for (int& v : adj[u]) {

            if (!visited[v]) {
                dfs(v, adj, visited);
            }
        }
    }
    bool isConnected(int V, vector<vector<int>>& adj) {


        int nonZeroDegree_edge = -1;

        for (int i = 0; i < V; i++) {

            if (adj[i].size() > 0) {
                nonZeroDegree_edge = i;
                break;
            }
        }

        if (nonZeroDegree_edge == -1) {
            return true;
        }

        vector<bool> visited(V, false);
        dfs(nonZeroDegree_edge, adj, visited);

        for (int i = 0; i < V; i++) {

            if (adj[i].size() > 0 && visited[i] == false) {
                return false;
            }
        }

        return true;
    }
    int isEulerCircuit(vector<vector<int>>& adj) {
        // code here

        int V = adj.size();

        if (isConnected(V, adj) == false) {
            return 0;
        }

        int oddCount = 0;

        for (int u = 0; u < V; u++) {

           if (adj[u].size() % 2 != 0) {
               oddCount++;
           }
        }

        if (oddCount > 2) {
            return 0;
        }

        if (oddCount == 2) {
            return 1;
        }

        return 2;
    }
};
```

*Generated on: 12/16/2026, 10:27:13 PM*