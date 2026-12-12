## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-height-roots/1?_gl=1*tyfocf*_up*MQ..&gclid=CjwKCAiA2-7YBhAJEiwAsJQcKZguGbgixYypRzhs-u-kyeG_qIliFRC22h3Ocd-4pE7rGXt9-FC27BoChX8QAvD_BwE&gbraid=0AAAAAC9yBkD7PFmtk9Rw2fx8WloaLmy_f)

### Problem Description

**Task:** Given an undirected graph with tree characteristics, consisting of V vertices numbered from 0 to V-1, represented by an adjacency list adj[][], where adj[u] contains all vertices connected to vertex u.Any vertex can be chosen as the root of the tree. Find all the vertices that, when chosen as the root, result in the minimum possible height of the tree.Note: The height of a rooted tree is defined as the maximum number of edges on the path from the root to any leaf node. Return the resulting vertices in any order.Examples: Input: adj[][] = [[2], [2], [0, 1, 3], [2, 4], [3]] Output: [2, 3]

#### Examples

##### Example 1

- **Explanation:** Only vertex 0 as root gives the minimum possible height, which is 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-12 21:10:58
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> minHeightRoot(vector<vector<int>>& adj) {
        // Code here
        int n = adj.size();
        int count = n;
        vector<int>edg(n);
        vector<int>ans;
        queue<int>q;
        if(n==1)return {0};

        for(int i=0;i<n;i++){
            if(adj[i].size()==1)q.push(i);
            edg[i] = adj[i].size();
        }

        while(count>2){

            int size = q.size();
            while(size--){

                int node = q.front();
                q.pop();
                count--;

                for(int i=0;i<adj[node].size();i++){
                    int v = adj[node][i];
                    edg[v]--;
                    if(edg[v]==1) q.push(v);
                }
            }
        }

        while(!q.empty()){
            ans.push_back(q.front());
            q.pop();
        }

        return ans;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-03-25 22:18:17
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
public:
    vector<int> minHeightRoot(int V, vector<vector<int>>& edges) {
        if (V == 1) return {0};
        
        vector<int> deg(V, 0);
        vector<vector<int>> adj(V);
        
        for (auto& e : edges) {
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);
            ++deg[e[0]];
            ++deg[e[1]];
        }
        
        queue<int> q;
        for (int i = 0; i < V; ++i)
            if (deg[i] == 1) q.push(i);
        
        vector<int> res;
        
        while (!q.empty()) {
            res.clear();
            int sz = q.size();
            
            while (sz--) {
                int u = q.front(); q.pop();
                res.push_back(u);
                
                for (int v : adj[u])
                    if (--deg[v] == 1) q.push(v);
            }
        }
        
        return res;
    }
};
```

*Generated on: 12/12/2026, 9:11:16 PM*