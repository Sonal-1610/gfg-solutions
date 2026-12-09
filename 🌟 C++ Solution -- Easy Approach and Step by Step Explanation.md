## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1?_gl=1*134t83h*_up*MQ..*_gs*MQ..&gclid=CjwKCAiAleTYBhA6EiwA9YSDKRJYaQHPiZPRiOcIdCZTwmHO-3d6S_RfnQ9jYZd_kisZ_vQetWD5ARoCb_gQAvD_BwE&gbraid=0AAAAAC9yBkARAkznAKOPQ64QXpmnuiTwt)

### Problem Description

**Task:** Given an undirected and weighted graph represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an edge between vertices u and v with weight w.Find the minimum weight cycle in the graph and return its total weight.Note: The graph is guaranteed to contain at least one cycle.Examples:Input: adj[][][] = [[[1, 2], [4, 3]], [[0, 2], [2, 2], [3, 1], [4, 1]], [[1, 2], [3, 4]], [[1, 1], [2, 4]], [[1, 1], [0, 3]]]Output: 6

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** Minimum-weighted cycle is 1 - > 3 - > 4 - > 1 with a total weight of 5(1 + 2 + 2).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(E * (V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-09 22:45:27
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int findMinCycle(vector<vector<vector<int>>>& adj) {
        int n = adj.size();
        const long long INF = LLONG_MAX / 4;
        long long ans = INF;

        for (int u = 0; u < n; u++) {
            for (int i = 0; i < (int)adj[u].size(); i++) {
                int v = adj[u][i][0];
                int w = adj[u][i][1];

                if (v < u) continue;          // each undirected edge handled once
                if (v == u) {                 // self-loop is itself a cycle
                    ans = min(ans, (long long)w);
                    continue;
                }

                // Dijkstra from u to v, ignoring this particular edge (index i at u)
                vector<long long> dist(n, INF);
                priority_queue<pair<long long,int>,
                               vector<pair<long long,int>>,
                               greater<pair<long long,int>>> pq;
                dist[u] = 0;
                pq.push({0, u});

                while (!pq.empty()) {
                    auto [d, x] = pq.top();
                    pq.pop();
                    if (d > dist[x]) continue;
                    if (d + w >= ans) break;  // can't improve the answer
                    if (x == v) {
                        ans = min(ans, d + w);
                        break;
                    }
                    for (int j = 0; j < (int)adj[x].size(); j++) {
                        if (x == u && j == i) continue;   // skip the removed edge
                        int y = adj[x][j][0];
                        int wt = adj[x][j][1];
                        if (dist[y] > d + wt) {
                            dist[y] = d + wt;
                            pq.push({dist[y], y});
                        }
                    }
                }
            }
        }
        return (int)ans;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2025-04-17 22:26:10
- **Status:** Correct
- **Marks:** 8

```cpp
class Pair {
public:
    int node, weight;
    Pair(int node, int weight) : node(node), weight(weight) {}

    bool operator<(const Pair& other) const {
        if (node != other.node)
            return node < other.node;
        return weight < other.weight;
    }
};

class Solution {
private:
    int dijkstra(int src, int dest, int V, const vector<set<Pair>>& adj) {
        vector<int> dist(V, INT_MAX);
        dist[src] = 0;

        typedef pair<int, int> pii; // {distance, node}
        priority_queue<pii, vector<pii>, greater<pii>> pq;
        pq.push(make_pair(0, src));

        while (!pq.empty()) {
            pii top = pq.top(); pq.pop();
            int d = top.first;
            int u = top.second;

            if (d > dist[u]) continue;

            for (const Pair& nei : adj[u]) {
                if (dist[nei.node] > dist[u] + nei.weight) {
                    dist[nei.node] = dist[u] + nei.weight;
                    pq.push(make_pair(dist[nei.node], nei.node));
                }
            }
        }

        return dist[dest];
    }

public:
    int findMinCycle(int V, vector<vector<int>>& edges) {
        vector<set<Pair>> adj(V);

        for (const auto& edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];
            adj[u].insert(Pair(v, w));
            adj[v].insert(Pair(u, w));
        }

        int ans = INT_MAX;

        for (const auto& edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];

            // Remove edge
            adj[u].erase(Pair(v, w));
            adj[v].erase(Pair(u, w));

            int minDist = dijkstra(u, v, V, adj);
            if (minDist != INT_MAX) {
                ans = min(ans, minDist + w);
            }

            // Add edge back
            adj[u].insert(Pair(v, w));
            adj[v].insert(Pair(u, w));
        }

        return (ans == INT_MAX ? -1 : ans);
    }
};
```

*Generated on: 12/9/2026, 10:45:48 PM*