## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-cycle/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V-1, represented by a 2D adjacency list adj[][], where adj[i] contains all vertices adjacent to vertex i.Find the length of the shortest cycle in the graph. If the graph does not contain any cycle, return -1. Note: A cycle is a path that starts and ends at the same vertex without repeating any edge or vertex (except the start/end vertex). The shortest cycle is the one with the minimum number of edges.Examples:Input: adj[][] = [[5, 6], [5, 6, 4], [6, 3], [2, 4], [3, 1], [0, 1], [0, 1, 2]]Output: 4

#### Examples

##### Example 1

- **Explanation:** Possible cycles include:1 - > 2 - > 6 - > 1 (length = 3)1 - > 2 - > 3 - > 4 - > 1 (length = 4)0 - > 5 - > 1 - > 6 - > 0 (length = 4)The smallest one is 1 - > 2 - > 6 - > 1, with length 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V  * (V + E))
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-10 22:20:58
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int shortCycle(vector<vector<int>>& adj) {
        int n = adj.size();
        int ans = INT_MAX;
        for (int start = 0; start < n; start++) {
            vector<int> dist(n, -1);
            vector<int> parent(n, -1);
            queue<int> q;
            dist[start] = 0;
            q.push(start);
            while (!q.empty()) {
                int u = q.front();
                q.pop();
                for (int v : adj[u]) {
                    if (dist[v] == -1) {
                        dist[v] = dist[u] + 1;
                        parent[v] = u;
                        q.push(v);
                    } else if (parent[u] != v) {
                        ans = min(ans, dist[u] + dist[v] + 1);
                    }
                }
            }
        }
        return ans == INT_MAX ? -1 : ans;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2025-10-31 22:01:43
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
  public:
  void dfs(int node ,vector<vector<int>>&adj , vector<int>& vis , int prev , int &ans){
        vis[node] = prev;
        for(auto i: adj[node]){
            if(vis[i] == 0)dfs(i , adj , vis , prev+1 , ans);
            else if(vis[node] - vis[i] >1){
                if(ans ==-1)ans = vis[node] - vis[i] +1;
                else ans = min (ans , vis[node] - vis[i] +1);
            }
            else if(vis[node] +1 < vis[i] )dfs(i , adj , vis , prev+1 ,ans );
        }
  }
    int shortCycle(int V, vector<vector<int>>& edges) {
        // Code here
        int ans = -1;
        vector<vector<int>>adj(V);
        for(auto i: edges){
            adj[i[0]].push_back(i[1]);
            adj[i[1]].push_back(i[0]);
        }
        vector<int>vis(V , 0);
        for(int i=0;i<V;i++){
            if(vis[i]==0 && adj.size()>0)dfs(i, adj , vis, 1, ans);
        }
        return ans;
        
    }
};
```

*Generated on: 12/10/2026, 10:21:23 PM*