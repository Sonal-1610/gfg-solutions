## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1?_gl=1*sil6qe*_up*MQ..*_gs*MQ..&gclid=Cj0KCQiA5snYBhDCARIsAAfbTj6BMqYJSu-jJ2HbzI5JWoCm-FqT95_mFevPlgIzgXWfuWFy4udpg-EaAovaEALw_wcB&gbraid=0AAAAAC9yBkBXlVu9YpJP4W2AbsDB3-xNy)

### Problem Description

**Task:** Given a directed graph with V vertices, numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[u] contains all vertices reachable from vertex u through a directed edge, check whether the graph contains a cycle.Return true if cycle exists, otherwise; return false.Note: The graph may have multiple connected components. Self-loops are allowed, but repeated edges are not allowed.Examples:Input: adj[][] = [[1], [2], [0, 3], []]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** The graph does not contain any cycle.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-04 21:17:49
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    bool isCyclic(vector<vector<int>>& adj) {
        // code here

        // if we could not find topological sort of a DAG means Graph is cycle

        int V = adj.size();
        int count = 0;

        queue<int> q;
        vector<int> indegree(V, 0);

        for (int u = 0; u < V; ++u) {

            for (int& v : adj[u]) {

                indegree[v]++;
            }
        }

        for (int u = 0; u < V; ++u) {

            if (indegree[u] == 0) {
                q.push(u);
            }
        }

        while (!q.empty()) {

            int u = q.front();
            q.pop();
            count++;

            for (int& v : adj[u])  {
                indegree[v]--;

                if (indegree[v] == 0) {
                    q.push(v);
                }
            }
        }

        return (count == V) ? false : true;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2025-04-07 22:16:55
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    bool help(int node,vector<int>&vis,vector<int>&rec,vector<vector<int>>&adj){
      
      vis[node]=true;
      rec[node]=true;
      for(auto &x:adj[node])
      {
          
          if(rec[x]) return true;
          if(help(x,vis,rec,adj)) return true;
      }
      rec[node]=false;
      return false;
  }
    bool isCyclic(int V, vector<vector<int>> &edges) {
        // code here
        vector<vector<int>>adj(V+1);
        for(auto &x:edges)
        {
            adj[x[0]].push_back(x[1]);
        }
        vector<int>vis(V+1,false),rec(V+1,false);
        
        bool flag=false;
        for(int i=0;i<V;i++)
        {
            if(!vis[i])
            {
                flag|=help(i,vis,rec,adj);
            }
        }
        return flag;
    }
};
```

*Generated on: 12/4/2026, 9:18:11 PM*