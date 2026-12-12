## 01. Maximum Sum Subarray of Size K

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1)

### Problem Description

**Task:** Given an array of integers arr[] and a number k. Return the maximum sum of a subarray of size k.Note: A subarray is a contiguous part of any given array.Examples:Input: arr[] = [100, 200, 300, 400], k = 2

#### Examples

##### Example 1

- **Output:**
```text
400
```
- **Explanation:** arr_3 = 400, which is maximum.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-12 21:53:20
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int maxSubarraySum(vector<int>& arr, int k) {
        // code here
        int n=arr.size();
        priority_queue<int>s;
        int sum=0;
        for(int i=0;i<k;i++){
            sum+=arr[i];
        }
        s.push(sum);
        for(int i=k;i<n;i++){
            sum+=arr[i]-arr[i-k];
            if(s.top()<sum){
                s.pop();
                s.push(sum);
            }
        }
        return s.top();
    }
};
```

*Generated on: 12/12/2026, 9:54:01 PM*