## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/is-it-a-tree/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V - 1 and an edge list edges[][], where each edge is represented as [u, v], indicating an edge between vertices u and v, check whether the graph is a tree.Return true if the graph is a tree; otherwise, return false.Note: The input graph can have self-loops and multiple edges.Examples:Input: V = 4, edges = [[0, 1], [0, 2], [1, 2], [2, 3]] Output: false

#### Examples

##### Example 1

- **Explanation:** The graph contains a cycle, therefore it is not a tree.

##### Example 2

- **Input:**
```text
V = 4, edges = [[0, 1], [1, 2], [2, 3]] Output: true
```
- **Explanation:** Every node is connected and the graph has no cycles, so it is a tree.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-17 22:26:10
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    bool isTree(int V, vector<vector<int>> &edges) {
        // code here
        //make a adjecency list
        vector<vector<int>> adj(V);
        int n=edges.size();
        int u,v;
        for(int i=0;i<n;i++){
            u=edges[i][0];
            v=edges[i][1];

            adj[u].push_back(v);
            adj[v].push_back(u);
        }

        vector<bool> visited(V,false);
        vector<int> parent(V,-1);

        visited[0]=true;
        queue<int> q;
        q.push(0);
        while(!q.empty()){
            int frontNode=q.front();
            q.pop();
            for(auto neigh: adj[frontNode]){
                if(visited[neigh]==true && neigh!=parent[frontNode]){
                    return false;
                }else if(!visited[neigh]){
                    visited[neigh]=true;
                    parent[neigh]=frontNode;
                    q.push(neigh);
                }
            }
        }
        // NEW: Check if all vertices are visited
                for(int i = 0; i < V; i++) {
                    if(!visited[i]) {
                        return false;
                    }
                }

        return true;
    }
};
```

*Generated on: 12/17/2026, 10:26:32 PM*