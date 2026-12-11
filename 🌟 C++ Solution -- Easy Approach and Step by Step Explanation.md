## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/diameter-of-a-graph/1?_gl=1*gobcfh*_up*MQ..*_gs*MQ..&gclid=CjwKCAiA2-7YBhAJEiwAsJQcKZguGbgixYypRzhs-u-kyeG_qIliFRC22h3Ocd-4pE7rGXt9-FC27BoChX8QAvD_BwE&gbraid=0AAAAAC9yBkD7PFmtk9Rw2fx8WloaLmy_f)

### Problem Description

**Task:** Given an undirected connected graph with V vertices numbered from 0 to V - 1, represented as an adjacency list adj[][], where adj[u] contains all vertices directly connected to vertex u.Find the diameter of the graph. Diameter of a graph is the number of edges in the longest path between any two vertices in the graph.Note: The graph does not contain any cycles.Examples:Input: adj[][] = [[1, 4], [0, 3, 2], [1, 5], [1], [0], [2]] Output: 4

#### Examples

##### Example 1

- **Explanation:** The longest path in the graph is from vertices 4 to vertices 5 (4 - > 0 - > 1 - > 2 - > 5).Input: adj[][] = [[2, 4, 3], [3, 6], [0], [0, 1, 5], [0], [3], [1]] Output: 4Explanation: The longest path in the graph is from vertices 2 to vertices 6 (2 - > 0 - > 3 - > 1 - > 6).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 21:36:15
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  private:
    pair<int, int> bfs(int node, vector<vector<int>> &adj) {
      int n = adj.size();
      int lastEndNode = 0;
      int distance = 0;
      vector<bool> visited(n, false);
      queue<pair<int, int>> q;
      q.push({node, 0});
      visited[node] = true;

      while (!q.empty()) {
        auto it = q.front();
        q.pop();
        int v = it.first, steps = it.second;
        lastEndNode = v;
        distance = steps;
        for (int &adjNode : adj[v]) {
          if (!visited[adjNode]) {
            visited[adjNode] = true;
            q.push({adjNode, steps + 1});
          }
        }
      }
      return {lastEndNode, distance};
    }

  public:
    int diameter(vector<vector<int>> &adj) {
      // Code here
      int lastEndNode = bfs(0, adj).first;
      return bfs(lastEndNode, adj).second;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2025-10-29 23:13:27
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int ans = 0;
    int solve(int node, vector<vector<int>> &adj, vector<int> &vis)
    {
        int max1 = 0, max2 = 0;
        for(auto it : adj[node])
        {
            if(!vis[it])
            {
                vis[it] = 1;
                int len = solve(it,adj,vis);
                if(len+1 > max1)
                {
                    max2 = max1;
                    max1 = len+1;
                }
                else
                    max2 = max(max2,len+1);
                vis[it] = 0;
            }
        }
        ans = max(ans, max1+max2);
        return max1;
    }
    int diameter(int V, vector<vector<int>>& edges) {
        int n = edges.size();
        vector<vector<int>> adj(V);
        for(int i=0; i<n; i++)
        {
            int u = edges[i][0];
            int v = edges[i][1];
            adj[u].push_back(v);
            adj[v].push_back(u);
        }
        vector<int> vis(V,0);
        vis[0] = 1;
        solve(0,adj,vis);
        return ans;
    }
};
```

*Generated on: 12/11/2026, 9:36:36 PM*