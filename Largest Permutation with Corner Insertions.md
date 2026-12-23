## 01. Largest Permutation with Corner Insertions

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/lexicographically-largest-permutation/1?_gl=1*i770ke*_up*MQ..*_gs*MQ..&gclid=CjwKCAiA_63ZBhBpEiwASTBhpFwFxDKySSSYh5YZE7mHE6-5mAYZaaT6pAkJSmHtHwushBywoLxpNBoCBc8QAvD_BwE&gbraid=0AAAAAC9yBkAE_qC1jR4ZOnHU-6Uu-biQG)

### Problem Description

**Task:** Given an array arr[] of positive integers, construct a result array with the lexicographically largest possible permutation and the following conditions.Result array is initially empty.Process the elements of arr[] from left to right.For each processed element of arr[], insert it either at the beginning or at the end of the result array.Examples:Input: arr[] = [3, 1, 2, 4]Output: [4, 3, 1, 2]Explanation: Insert 3 into the empty array. Append 1 and 2 at the end, then insert 4 at the beginning to obtain the lexicographically largest permutation.Input: arr[] = [2, 5, 1, 7, 3]Output: [7, 5, 2, 1, 3]Explanation: Insert 2 at the beginning, followed by 5 and 7 at the beginning. Append 1 and 3 at the end to obtain the lexicographically largest permutation.Input: arr[] = [1, 2, 3, 4]Output: [4, 3, 2, 1]Explanation: Insert each element at the beginning to obtain the lexicographically largest permutation.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (3)

#### Solution 1 (C++)

- **Submitted:** 2026-12-23 23:18:30
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> largestPermutation(vector<int> &arr) {
        // code here
        int n=arr.size();
        deque<int> dq;

        for(int i=0;i<n;i++){
            if(dq.empty()){
                dq.push_back(arr[i]);
            }else{
                if( arr[i] >= dq.front() ){
                    dq.push_front( arr[i] );
                }else {
                    dq.push_back(arr[i]);
                }
            }
        }
        vector<int> ans;
        while(!dq.empty()){
            ans.push_back( dq.front() );
            dq.pop_front();
        }
        return ans;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-23 23:18:13
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> largestPermutation(vector<int> &arr) {
        // code here
        int n=arr.size();
        deque<int> dq;

        for(int i=0;i<n;i++){
            if(dq.empty()){
                dq.push_back(arr[i]);
            }else{
                if( arr[i] >= dq.front() ){
                    dq.push_front( arr[i] );
                }else {
                    dq.push_back(arr[i]);
                }
            }
        }
        vector<int> ans;
        while(!dq.empty()){
            ans.push_back( dq.front() );
            dq.pop_front();
        }
        return ans;
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2026-12-23 23:08:01
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> largestPermutation(vector<int> &arr) {
        // code here
        int n=arr.size();
        deque<int> dq;

        for(int i=0;i<n;i++){
            if(dq.empty()){
                dq.push_back(arr[i]);
            }else{
                if( arr[i] >= dq.front() ){
                    dq.push_front( arr[i] );
                }else {
                    dq.push_back(arr[i]);
                }
            }
        }
        vector<int> ans;
        while(!dq.empty()){
            ans.push_back( dq.front() );
            dq.pop_front();
        }
        return ans;
    }
};
```

*Generated on: 12/23/2026, 11:18:49 PM*