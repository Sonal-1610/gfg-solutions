## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1?_gl=1*xkcq3y*_up*MQ..&gclid=Cj0KCQiA2rTYBhDKARIsAG12UalstkY-O-TXO4qRBauoOUPY8SKjxgWsPaFjJoHFIaBixkIxYnbFbPAaAoJ5EALw_wcB&gbraid=0AAAAAC9yBkDgL5Bmr2h4YYqxycGzCz3e6)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[u] contains all vertices adjacent to vertex u, find if the graph contains a cycle.Return true if the graph contains a cycle; otherwise, return false.Note: The graph may consist of multiple connected components.Examples:Input: adj[][] = [[1, 2], [0, 2], [0, 1, 3], [2]]

#### Examples

##### Example 1

- **Output:**
```text
true 1 - > 2 - > 0 - > 1 is a cycle.
```

##### Example 2

- **Input:**
```text
adj[][] = [[1], [0, 2], [1, 3], [2]]
```
- **Output:**
```text
false No cycle in the graph.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (3)

#### Solution 1 (C++)

- **Submitted:** 2026-12-01 21:36:40
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  private:
    bool bfs(int start, const vector<vector<int>>& adj, vector<bool>& visited) {
        queue<pair<int, int>> q;
        visited[start] = true;
        q.push({start, -1});

        while (!q.empty()) {
            int curr = q.front().first;
            int parent = q.front().second;
            q.pop();

            for (int neighbor : adj[curr]) {
                if (!visited[neighbor]) {
                    visited[neighbor] = true;
                    q.push({neighbor, curr});
                } else if (neighbor != parent) {
                    return true;
                }
            }
        }

        return false;
    }

  public:
    bool isCycle(vector<vector<int>>& adj) {
        int V = adj.size();
        vector<bool> visited(V, false);

        for (int i = 0; i < V; i++) {
            if (!visited[i] && bfs(i, adj, visited)) {
                return true;
            }
        }

        return false;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-01 21:36:32
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  private:
    bool bfs(int start, const vector<vector<int>>& adj, vector<bool>& visited) {
        queue<pair<int, int>> q;
        visited[start] = true;
        q.push({start, -1});

        while (!q.empty()) {
            int curr = q.front().first;
            int parent = q.front().second;
            q.pop();

            for (int neighbor : adj[curr]) {
                if (!visited[neighbor]) {
                    visited[neighbor] = true;
                    q.push({neighbor, curr});
                } else if (neighbor != parent) {
                    return true;
                }
            }
        }

        return false;
    }

  public:
    bool isCycle(vector<vector<int>>& adj) {
        int V = adj.size();
        vector<bool> visited(V, false);

        for (int i = 0; i < V; i++) {
            if (!visited[i] && bfs(i, adj, visited)) {
                return true;
            }
        }

        return false;
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2025-04-04 22:14:38
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    
        bool isCycle(int V, vector<vector<int>>& edges) {
        // Code here
        vector<int>adj[V];
        for(auto &it:edges){
            int u=it[0];
            int v=it[1];
            adj[u].push_back(v);
            adj[v].push_back(u);
        }
        
        vector<bool>vis(V, 0);
        vector<int>par(V, -1);
        
        for(int i=0; i<V; i++){
            if(!vis[i]){
                queue<int>q;
                q.push(i);
                vis[i]=1;
                while(!q.empty()){
                    int node=q.front();
                    q.pop();
                    
                    for(auto &ngbr:adj[node]){
                        if(!vis[ngbr]){
                            vis[ngbr]=1;
                            par[ngbr]=node;
                            q.push(ngbr);
                        }else if(par[node]!=ngbr) return 1;
                    }
                }
            }
        }
        return 0;
    }
        
    
};
```

*Generated on: 12/1/2026, 9:37:05 PM*