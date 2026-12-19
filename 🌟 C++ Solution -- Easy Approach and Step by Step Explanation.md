## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimize-the-heights3351/1?_gl=1*n63qnq*_up*MQ..*_gs*MQ..&gclid=Cj0KCQiA85jZBhCrARIsAE592k8gGVo9BkBGlWB7wr_6oI2S3DP-sGLWZHi9krnkCvudeflnCgg0EtEaAp-SEALw_wcB&gbraid=0AAAAAC9yBkDAjeqx73xvTtqzRNkXcIpI5)

### Problem Description

**Task:** Given an array arr[] representing the heights of n towers and a positive integer k. For each tower, perform exactly one of the following operations exactly once:Increase its height by k, orDecrease its height by k.After performing the operation on every tower, the height of any tower must not become negative.Return the minimum possible difference between the heights of the tallest and the shortest towers after modifying all the towers.Examples :Input: k = 2, arr[] = [1, 5, 8, 10]

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** The array can be modified as [1+k, 5-k, 8-k, 10-k] = [3, 3, 6, 8]. The difference between the largest and the smallest is 8-3 = 5.

##### Example 2

- **Input:**
```text
k = 3, arr[] = [3, 9, 12, 16, 20]
```
- **Output:**
```text
11
```
- **Explanation:** The array can be modified as [3+k, 9+k, 12-k, 16-k, 20-k] = [6, 12, 9, 13, 17]. The difference between the largest and the smallest is 17-6 = 11.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (4)

#### Solution 1 (C++)

- **Submitted:** 2026-12-19 22:08:47
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
public:
    int getMinDiff(vector<int>& arr, int k) {
        int n = arr.size();
        if (n == 1) return 0;  // If there's only one tower, difference is 0.

        // Sort the array to handle elements in order.
        sort(arr.begin(), arr.end());

        // Initialize the result as the difference between the max and min height in the sorted array.
        int result = arr[n - 1] - arr[0];

        // The smallest possible height and largest possible height after adjusting with k
        int smallest = arr[0] + k;
        int largest = arr[n - 1] - k;

        // Traverse through the array to explore the different possibilities
        for (int i = 0; i < n - 1; i++) {
            int minHeight = min(smallest, arr[i + 1] - k);
            int maxHeight = max(largest, arr[i] + k);

            // If the new height is negative, skip to avoid invalid cases
            if (minHeight < 0) continue;

            // Update the result with the minimum possible difference
            result = min(result, maxHeight - minHeight);
        }

        return result;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2025-09-12 22:01:25
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
public:
    int getMinDiff(vector<int>& arr, int k) {
        int n = arr.size();
        if (n == 1) return 0;

        sort(arr.begin(), arr.end());

        int ans = arr[n-1] - arr[0];  // initial difference

        int smallest = arr[0] + k;
        int largest = arr[n-1] - k;

        for (int i = 0; i < n-1; i++) {
            int minH = min(smallest, arr[i+1] - k);
            int maxH = max(largest, arr[i] + k);

            if (minH < 0) continue;  // skip if height becomes negative

            ans = min(ans, maxH - minH);
        }

        return ans;
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2024-11-29 20:11:38
- **Status:** Correct
- **Marks:** 0

```cpp
// User function template for C++

class Solution {
  public:
    int getMinDiff(vector<int> &arr, int k) {
        // code here
          int n = arr.size();
        sort(arr.begin(),arr.end());
        int min_diff = arr[n-1] - arr[0];
        for(int i = 1; i < n; i++){
            if(arr[i] < k) continue;
            int mini = min(arr[0] + k, arr[i] - k);
            int maxi = max(arr[n-1] - k, arr[i-1] + k);
            min_diff = min(min_diff, maxi - mini);
        }
        return min_diff;
    }
};
```

#### Solution 4 (C++)

- **Submitted:** 2024-09-17 21:47:43
- **Status:** Correct
- **Marks:** 4

```cpp
// User function template for C++

class Solution {
  public:
    int getMinDiff(vector<int> &arr, int k) {
        int n = arr.size();
        sort(arr.begin(),arr.end());
        int min_diff = arr[n-1] - arr[0];
        for(int i = 1; i < n; i++){
            if(arr[i] < k) continue;
            int mini = min(arr[0] + k, arr[i] - k);
            int maxi = max(arr[n-1] - k, arr[i-1] + k);
            min_diff = min(min_diff, maxi - mini);
        }
        return min_diff;
    }
};
```

*Generated on: 12/19/2026, 10:09:11 PM*