## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-path-in-weighted-undirected-graph/1)

### Problem Description

**Task:** Given an undirected weighted graph with V vertices numbered from 1 to V, represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an undirected edge between vertices u and v with weight w.You are also given two vertices src and dest. Find the shortest path from src to dest.If multiple shortest paths exist with the same total weight, return the one whose sequence of vertices is lexicographically smallest.If no path exists between src and dest, return {-1}.Note: The graph contains only positive-weighted edges, and the adjacency list follows 1-based indexing.Examples:Input: adj[][][] = [[[2, 2], [4, 1]], [[1, 2], [5, 5], [3, 4]], [[2, 4], [4, 3], [5, 1]], [[1, 1], [3, 3]], [[2, 5], [3, 1]]], src = 1, dest = 5Output: [1, 4, 3, 5]

#### Examples

##### Example 1

- **Explanation:** Since there is no path between vertices 1 and 5, so return [-1].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O((V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-18 22:21:41
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> shortestPath(vector<vector<vector<int>>> &adj, int src, int dest) {
        int n = adj.size();

        vector<int> dist(n+1, INT_MAX);
        vector<int> parent(n+1, 0);

        for(int i = 1; i<= n ; i++){
            parent[i] = i;
        }

        // we will use reverse traverseal to create lexicographically smallest
        dist[dest] = 0;

        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;

        pq.push({0, dest});

        while(!pq.empty()){
            auto temp = pq.top();
            int node = temp.second;
            int weight = temp.first;
            pq.pop();

            if (weight > dist[node]) continue;

            if(dist[node] != INT_MAX){
                for(auto it: adj[node-1]){
                    int adjNode = it[0];
                    int w = it[1];

                    if(w + weight < dist[adjNode]){
                        dist[adjNode] = w + weight;
                        pq.push({w + weight, adjNode});
                        parent[adjNode] = node;
                    }
                    else if(w + weight == dist[adjNode] && node < parent[adjNode]){
                        parent[adjNode] = node;
                    }
                }
            }
        }

        if(dist[src] == INT_MAX) return {-1};

        int node = src;
        vector<int> ans;

        while(parent[node] != node){
            ans.push_back(node);
            node = parent[node];
        }
        ans.push_back(dest);

        return ans;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-18 22:21:32
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> shortestPath(vector<vector<vector<int>>> &adj, int src, int dest) {
        int n = adj.size();

        vector<int> dist(n+1, INT_MAX);
        vector<int> parent(n+1, 0);

        for(int i = 1; i<= n ; i++){
            parent[i] = i;
        }

        // we will use reverse traverseal to create lexicographically smallest
        dist[dest] = 0;

        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;

        pq.push({0, dest});

        while(!pq.empty()){
            auto temp = pq.top();
            int node = temp.second;
            int weight = temp.first;
            pq.pop();

            if (weight > dist[node]) continue;

            if(dist[node] != INT_MAX){
                for(auto it: adj[node-1]){
                    int adjNode = it[0];
                    int w = it[1];

                    if(w + weight < dist[adjNode]){
                        dist[adjNode] = w + weight;
                        pq.push({w + weight, adjNode});
                        parent[adjNode] = node;
                    }
                    else if(w + weight == dist[adjNode] && node < parent[adjNode]){
                        parent[adjNode] = node;
                    }
                }
            }
        }

        if(dist[src] == INT_MAX) return {-1};

        int node = src;
        vector<int> ans;

        while(parent[node] != node){
            ans.push_back(node);
            node = parent[node];
        }
        ans.push_back(dest);

        return ans;
    }
};
```

*Generated on: 12/18/2026, 10:21:55 PM*