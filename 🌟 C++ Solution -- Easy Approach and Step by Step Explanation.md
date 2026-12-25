## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nth-term-in-product-of-previous-k-terms-series/1?_gl=1*eh6h02*_up*MQ..&gclid=CjwKCAiA_63ZBhBpEiwASTBhpFwFxDKySSSYh5YZE7mHE6-5mAYZaaT6pAkJSmHtHwushBywoLxpNBoCBc8QAvD_BwE&gbraid=0AAAAAC9yBkAE_qC1jR4ZOnHU-6Uu-biQG)

### Problem Description

**Task:** Given an integer n and an array arr[] of size k, representing the first k terms of a sequence, find the term F(n). Each subsequent term is defined as the product of the previous k terms.The sequence is defined as follows:F(i) = arr[i], for 0 ≤ i < k.F(i) = F(i - 1) × F(i - 2) × ... × F(i - k), for i ≥ k.Here, F(i) represents the term at index i. Since the answer can be very large, return it modulo 10⁹ + 7.Note: The sequence follows zero-based indexing.Examples:Input: n = 5, arr[] = [1, 2]Output: 32Explanation: Each term is the product of the previous two terms. The sequence is [1, 2, 2, 4, 8, 32]. Therefore, F_5 = 32.Input: n = 5, arr[] = [1, 2, 3]Output: 648Explanation: Each term is the product of the previous three terms. The sequence is [1, 2, 3, 6, 36, 648]. Therefore, F_5 = 648.Input: n = 7, arr[] = [2, 3]Output: 408146688Explanation: The sequence is [2, 3, 6, 18, 108, 1944, 209952, 408146688]. Therefore, F_7 = 408146688.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-25 21:49:46
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int findNthTerm(int n, vector<int>& arr) {
        const long long MOD = 1e9 + 7;
        int k = arr.size();
        if (n < k) return arr[n] % MOD;

        deque<long long> dq;
        for (int x : arr) {
            dq.push_back(x % MOD);
        }

        int old = 0;        
        long long pre = 1;  
        for (int i = k; i <= n; i++) {
           
            if (old == 0) {
                for (int j = k - 2; j >= 0; j--) {
                    dq[j] = (dq[j] * dq[j + 1]) % MOD;
                }
                old = k;
                pre = 1;
            }

            
            long long term = (dq.front() * pre) % MOD;

            dq.pop_front();
            old--;

            dq.push_back(term);
            pre = (pre * term) % MOD;
        }

        return dq.back();
    }
};
```

*Generated on: 12/25/2026, 9:50:03 PM*