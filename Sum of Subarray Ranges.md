## 01. Sum of Subarray Ranges

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges--102202/1)

### Problem Description

**Task:** Given an integer array arr[], find the sum of the ranges of all possible non-empty subarrays. The range of a subarray is defined as the difference between its maximum and minimum elements (i.e., maximum - minimum).Note: The sum of all subarray ranges is guaranteed to fit in a 32-bit signed integer.Examples:Input: arr[] = [1, 2, 3]Output: 4Explanation: All possible non-empty subarrays and their corresponding ranges are:[1] - > 1 - 1 = 0[2] - > 2 - 2 = 0[3] - > 3 - 3 = 0[1, 2] - > 2 - 1 = 1[2, 3] - > 3 - 2 = 1[1, 2, 3] - > 3 - 1 = 2Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 1 + 1 + 2 = 4.Input: arr[] = [-32, 0, -2, 72]Output: 318Explanation: All possible non-empty subarrays and their corresponding ranges are:[-32] - > -32 - (-32) = 0[0] - > 0 - 0 = 0[-2] - > -2 - (-2) = 0[72] - > 72 - 72 = 0[-32, 0] - > 0 - (-32) = 32[0, -2] - > 0 - (-2) = 2[-2, 72] - > 72 - (-2) = 74[-32, 0, -2] - > 0 - (-32) = 32[0, -2, 72] - > 72 - (-2) = 74[-32, 0, -2, 72] - > 72 - (-32) = 104Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 0 + 32 + 2 + 74 + 32 + 74 + 104 = 318.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-28 22:44:15
- **Status:** Correct
- **Marks:** 4

```cpp
using ll=long long;
class Solution {
  public:
    int subarrayRanges(vector<int>& arr) {
        // code here
        ll n=arr.size();
        vector<ll>pge(n,-1);
        stack<ll>st;
        for(int i=0;i<n;i++)
        {
            while(!st.empty()&&arr[st.top()]<=arr[i])
            st.pop();
            if(!st.empty())
            pge[i]=st.top();
            st.push(i);
        }
        vector<ll>nge(n,n);
        while(!st.empty())
        st.pop();
        for(int i=n-1;i>=0;i--)
        {
            while(!st.empty()&&arr[st.top()]<arr[i])
            st.pop();
            if(!st.empty())
            nge[i]=st.top();
            st.push(i);
        }
        ll sum=0;
        for(int i=0;i<n;i++)
        {
            long long left=i-pge[i];
            long long right=nge[i]-i;
            sum+=arr[i]*left*right;
        }
        while(!st.empty())
        st.pop();
        vector<ll>pse(n,-1);
        for(int i=0;i<n;i++)
        {
            while(!st.empty()&&arr[st.top()]>=arr[i])
            st.pop();
            if(!st.empty())
            pse[i]=st.top();
            st.push(i);
        }
        vector<ll>nse(n,n);
        while(!st.empty())
        st.pop();
        for(int i=n-1;i>=0;i--)
        {
            while(!st.empty()&&arr[st.top()]>arr[i])
            st.pop();
            if(!st.empty())
            nse[i]=st.top();
            st.push(i);
        }
        for(int i=0;i<n;i++)
        {
            long long left=i-pse[i];
            long long right=nse[i]-i;
            sum-=arr[i]*left*right;
        }
        return sum;
    }
};
```

*Generated on: 12/28/2026, 10:44:46 PM*