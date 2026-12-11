## 01. Multiply Left and Right Array Sums

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/multiply-left-and-right-array-sum1555/1?source=explore)

### Problem Description

**Task:** Given an array of integers arr[], divide it into two subarrays left and right such that left contains the first half of the elements and right contains the remaining elements. If the size of the array is odd, the right subarray contains one extra element. Compute the sum of elements in both subarrays and return the product of these two sums.Examples :Input : arr = [1, 2, 3, 4]

#### Examples

##### Example 1

- **Output:**
```text
21
```
- **Explanation:** Sum up an array from index 0 to 1 = 3, Sum up an array from index 2 to 3 = 7. Their multiplication is 21.

##### Example 2

- **Input:**
```text
arr = [1, 2]
```
- **Output:**
```text
2 Explanation: Their multiplication is 1*2 is equal to 2.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-12 00:01:38
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int multiply(vector<int> &arr) {
        // code here
        int n=arr.size();
        int n1=0;
        int n2=0;
        for(int i=0;i<n;i++){
            if(i<n/2){
                n1+=arr[i];
            } else {
                n2+=arr[i];
            }
        }
        return (n1*n2);
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-12 00:00:59
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    int multiply(vector<int> &arr) {
        // code here
        int n=arr.size();
        int n1=0;
        int n2=0;
        for(int i=0;i<n;i++){
            if(i<n/2){
                n1+=arr[i];
            } else {
                n2+=arr[i];
            }
        }
        return (n1*n2);
    }
};
```

*Generated on: 12/12/2026, 12:01:42 AM*