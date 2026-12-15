## 01. 75 DAYS GFG POTD CHALLENGE DAY 56

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/level-of-nodes-1587115620/1?_gl=1*xmebwv*_up*MQ..&gclid=CjwKCAiA2-7YBhAJEiwAsJQcKZguGbgixYypRzhs-u-kyeG_qIliFRC22h3Ocd-4pE7rGXt9-FC27BoChX8QAvD_BwE&gbraid=0AAAAAC9yBkD7PFmtk9Rw2fx8WloaLmy_f)

### Problem Description

**Task:** Given an undirected acyclic graph with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], and an integer x, find the level of vertex x.The level of a vertex is the minimum number of edges required to reach it from vertex 0. Return -1 if vertex x is not reachable from vertex 0.Examples:Input: adj[][] = [[1, 2], [0, 3], [0, 4], [1], [2]], x = 4 Output: 2

#### Examples

##### Example 1

- **Explanation:** The path from vertex 0 to vertex 4 is 0 - > 2 - > 4, which contains 2 edges. Therefore, the level of vertex 4 is 2.

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [0, 3], [0, 5], [1], [6], [2], [4]], x = 4 Output: -1
```
- **Explanation:** Vertex 4 is not connected to vertex 0. Therefore, vertex 4 cannot be reached from vertex 0, so the answer is -1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-15 21:39:51
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int helper(int start, int end, vector<vector<int>>&adj, vector<bool>&visited){
        if(start == end)return 0;
        visited[start] = true;
        int dist = INT_MAX;
        for(auto it : adj[start]){
            if(visited[it])continue;
            int temp = helper(it, end, adj, visited);
            if(temp == INT_MAX)continue;
            dist = fmin(dist, 1 + temp);
        }
        return dist;
    }
    int nodeLevel(vector<vector<int>>& adj, int x) {
        // code here
        vector<bool>visited(adj.size(), false);
        int ans = helper(0, x, adj, visited);
        return ans == INT_MAX ? -1 : ans;
    }
};
```

*Generated on: 12/15/2026, 9:40:14 PM*