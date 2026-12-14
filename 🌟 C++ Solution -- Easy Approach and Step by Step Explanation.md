## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/kill-captain-america0228/1)

### Problem Description

**Task:** Given a directed graph with n rooms and unidirectional gates represented by a 2D array gates[][], where each gate connects one room to another, find the number of rooms that are reachable from all other rooms.A room is considered reachable from another room if there exists a direct gate or a path consisting of one or more gates connecting them.Return the total number of rooms that can be reached from every other room.Examples:Input: n = 5, gates[][] = [[1, 2], [2, 3], [3, 4], [4, 3], [5, 4]]

#### Examples

##### Example 1

- **Output:**
```text
1Explanation: There is a directed gate from room 1 to room 2. Therefore, room 2 is reachable from every other room, whereas room 1 is not reachable from room 2. Hence, the answer is 1.
```
- **Explanation:** Vertices 3 and 4 are reachable from all rooms. Rooms 3 and 4 form a cycle, so each of them is reachable from the other. Also, rooms 1, 2, and 5 can reach this group of rooms. Input: n = 2, gates[][] = [[1, 2]]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(n + m)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-14 22:13:18
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
  public:
    int reachableRooms(int n, vector<vector<int>>& gates) {
        vector<vector<int>> adj(n + 1), radj(n + 1);
        for (auto &g : gates) {
            int u = g[0], v = g[1];
            adj[u].push_back(v);
            radj[v].push_back(u);
        }
        vector<bool> vis(n + 1, false);
        vector<int> order;
        function<void(int)> dfs1 = [&](int u) {
            vis[u] = true;
            for (int v : adj[u]) if (!vis[v]) dfs1(v);
            order.push_back(u);
        };
        for (int i = 1; i <= n; i++) if (!vis[i]) dfs1(i);
        vector<int> comp(n + 1, -1);
        int cid = 0;
        function<void(int, int)> dfs2 = [&](int u, int c) {
            comp[u] = c;
            for (int v : radj[u]) if (comp[v] == -1) dfs2(v, c);
        };
        for (int i = n - 1; i >= 0; i--) {
            int u = order[i];
            if (comp[u] == -1) dfs2(u, cid++);
        }
        vector<int> outdeg(cid, 0);
        for (int u = 1; u <= n; u++) {
            for (int v : adj[u]) {
                if (comp[u] != comp[v]) outdeg[comp[u]]++;
            }
        }
        int sinks = 0, sinkId = -1;
        for (int i = 0; i < cid; i++) {
            if (outdeg[i] == 0) {
                sinks++;
                sinkId = i;
            }
        }
        if (sinks != 1) return 0;
        int cnt = 0;
        for (int i = 1; i <= n; i++) if (comp[i] == sinkId) cnt++;
        return cnt;
    }
};
```

*Generated on: 12/14/2026, 10:13:38 PM*