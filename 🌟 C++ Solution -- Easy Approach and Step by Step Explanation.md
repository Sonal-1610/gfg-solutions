## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1?_gl=1*1wpb3kk*_up*MQ..*_gs*MQ..&gclid=CjwKCAiA8t7YBhB2EiwAzCSaBLaqNkv4pl7nH9eFkJt9Y1Y5q-6Ld4eI4JXAh5unwlNQISOnHG0NRxoCuJIQAvD_BwE&gbraid=0AAAAAC9yBkAmsYmjeMeWSDHRL3Zlom3e2)

### Problem Description

**Task:** Given an undirected, weighted, and connected graph represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an edge between vertices u and v with weight w.A Minimum Spanning Tree (MST) is a subset of edges that connects all vertices of the graph without forming any cycle and has the minimum possible total edge weight.Find the total weight of the Minimum Spanning Tree (MST) using Prim's Algorithm.Examples:Input: adj[][][] = [[[1, 5], [2, 1]], [[0, 5], [2, 3]], [[0, 1], [1, 3]]]

#### Examples

##### Example 1

- **Output:**
```text
4 The MST contains edges (0, 2) with weight 1 and (1, 2) with weight 3. The total weight is 1 + 3 = 4.Input: adj[][][] = [[[1, 5]], [[0, 5]]] Output: 5 Explanation: Only one Spanning Tree is possible which has a weight of 5.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O((V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-08 22:17:35
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int primMST(vector<vector<vector<int>>> &adj) {
        // code here

        int V = adj.size();

        vector<bool> visited(V, false);

        int sum = 0;

        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;

        pq.push({0, 0});

        while (!pq.empty()) {

            auto [wt, u] = pq.top();
            pq.pop();

            if (visited[u]) continue;

            sum += wt;

            visited[u] = true;

            for (auto& edge : adj[u]) {

                int v = edge[0];
                int w = edge[1];

                pq.push({w, v});
            }
        }

        return sum;
    }
};
```

*Generated on: 12/8/2026, 10:17:56 PM*