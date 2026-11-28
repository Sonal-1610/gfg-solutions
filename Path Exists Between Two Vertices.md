## 01. Path Exists Between Two Vertices

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/path-exists/1?_gl=1*1e0blil*_up*MQ..*_gs*MQ..&gclid=CjwKCAiAlKrYBhBuEiwA4o3xozm915luB4URu2Z9W8K6ixYS6V2PGBK5JP3Wo4qr_NkZIZ0SwZDXhBoCogIQAvD_BwE&gbraid=0AAAAAC9yBkAwB6MqJA3LwfL39lJhN452T)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[i] contains all vertices adjacent to vertex i. Also given two vertices u and v, check whether a path exists between them.Return true if a path exists, otherwise return false.Examples: Input: adj[][] = [[2, 3], [2], [0, 1], [0], [5], [4]], u = 1, v = 5Output: falseExplanation: There is no path from vertex 1 to vertex 5.Input: adj[][] = [[2, 3], [2], [0, 1], [0], [5], [4]], u = 2, v = 3

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** We can reach vertex 3 from vertex 2 via vertex 0.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-11-28 22:39:30
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    bool checkPath(vector<vector<int>> &adj, int u, int v) {
        int n = adj.size();
        vector<bool> vis(n, false);
        queue<int> q;
        q.push(u);
        vis[u] = true;
        while (!q.empty()) {
            int curr = q.front();
            q.pop();
            if (curr == v) return true;
            for (int nei : adj[curr]) {
                if (!vis[nei]) {
                    vis[nei] = true;
                    q.push(nei);
                }
            }
        }
        return false;
    }
};
```

*Generated on: 11/28/2026, 10:39:51 PM*