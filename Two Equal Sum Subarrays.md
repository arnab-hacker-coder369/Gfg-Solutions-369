## 01. Two Equal Sum Subarrays

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/split-an-array-into-two-equal-sum-subarrays/1)

### Problem Description

**Task:** Given an array of integers arr[], return true if it is possible to split it in two subarrays (without reordering the elements), such that the sum of the two subarrays are equal. If it is not possible then return false.Examples:Input: arr[] = [1, 2, 3, 4, 5, 5]Output: trueExplanation: We can divide the array into [1, 2, 3, 4] and [5, 5]. The sum of both the subarrays are 10.Input: arr[] = [4, 3, 2, 1]Output: falseExplanation: We cannot divide the array into two subarrays with equal sum.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-13 00:20:28
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    bool canSplit(vector<int>& arr) {
        int n = arr.size();
        int sum1 = 0, sum2 = 0;
        int left = 0, right = n - 1;

        while (left <= right) {
            if (sum1 <= sum2) {
                sum1 += arr[left];
                left++;
            } else {
                sum2 += arr[right];
                right--;
            }
        }

        return (sum1 == sum2);
    }
};
```

*Generated on: 12/13/2026, 12:35:11 AM*