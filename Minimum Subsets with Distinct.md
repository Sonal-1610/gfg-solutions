## 01. Minimum Subsets with Distinct

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-subsets-with-distinct-elements/1?_gl=1*xhsu23*_up*MQ..*_gs*MQ..&gclid=CjwKCAiA0c3ZBhAoEiwAYgvBU37xBO0mZIvjf7xgK56ZtHnOK5vQhdvz8N1AGN64bysmhDLF6QGCnBoCuwoQAvD_BwE&gbraid=0AAAAAC9yBkBXqa_q_SHATOlY9gZPBSqkX)

### Problem Description

**Task:** Given an integer array arr[], divide its elements into minimum number of subsets such that no subset contains duplicate elements.Examples:Input: arr[] = [1, 2, 3, 4]Output: 1Explanation: All elements are distinct, so the entire array can be placed in a single subset: [1, 2, 3, 4].Input: arr[] = [1, 2, 3, 3]Output: 2Explanation: Since the element 3 appears twice, at least two subsets are required. We can partition the array into two subsets [1, 2, 3] and [3] or [1, 3] and [2, 3] such that both subsets have distinct elements.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-29 23:04:58
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int minSubsets(vector<int>& arr) {
        unordered_map<int,int> freq;
        int ans=0;
        for(int x:arr){
            freq[x]++;
            ans=max(ans,freq[x]);
        }
        return ans;
    }
};
```

*Generated on: 12/29/2026, 11:05:19 PM*