## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/ancestor-nodes-in-dag/1?_gl=1*138ra31*_up*MQ..*_gs*MQ..&gclid=Cj0KCQiArNTYBhCTARIsAFDons_TU6Sk4rJzFYpgofBesQY_b6KxcwjRh5MGWdMpjPHf7KEhQt0cBm8aAsQnEALw_wcB&gbraid=0AAAAAC9yBkBcmgR09ux0bPCUFNl-Lnxgb)

### Problem Description

**Task:** Given a Directed Acyclic Graph (DAG) with V vertices numbered from 0 to V - 1, represented as an adjacency list adj[][], where adj[u] contains all vertices directly reachable from vertex u.Return a 2D array containing all ancestors of each vertex, sorted in ascending order.A vertex u is considered an ancestor of vertex v if there exists a directed path from u to v in the graph.Examples:Input: adj[][] = [[4], [2], [], [], [1, 3]]Output: [[], [0, 4], [0, 1, 4], [0, 4], [0]]

#### Examples

##### Example 1

- **Explanation:** There is no ancestor of 0. Ancestors of 1 are 0, 4. Ancestors of 2 are 0, 1, 4. Ancestors of 3 are 0, 4. Ancestors of 4 is 0.

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [2], [3], []]Output: [[], [0], [0, 1], [0, 1, 2]] There is no ancestor of 0. Ancestors of 1 is 0. Ancestors of 2 are 0, 1. Ancestors of 3 are 0, 1, 2.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V * (V + E))
- **Expected Auxiliary Space Complexity:** O(V^2)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-06 22:12:10
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<vector<int>> findAncestors(vector<vector<int>> &adj) {
        int V = adj.size();
        vector<vector<int>> rev(V);
        for (int u = 0; u < V; u++) {
            for (int v : adj[u]) {
                rev[v].push_back(u);
            }
        }
        vector<vector<int>> ans(V);
        for (int i = 0; i < V; i++) {
            vector<bool> vis(V, false);
            vector<int> temp;
            function<void(int)> dfs = [&](int node) {
                vis[node] = true;
                for (int nei : rev[node]) {
                    if (!vis[nei]) {
                        temp.push_back(nei);
                        dfs(nei);
                    }
                }
            };
            dfs(i);
            sort(temp.begin(), temp.end());
            ans[i] = temp;
        }
        return ans;
    }
};
```

*Generated on: 12/6/2026, 10:12:31 PM*