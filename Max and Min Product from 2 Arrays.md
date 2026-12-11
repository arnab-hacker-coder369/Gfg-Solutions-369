## 01. Max and Min Product from 2 Arrays

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/product-of-maximum-in-first-array-and-minimum-in-second3943/1?source=explore)

### Problem Description

**Task:** Given two arrays of arr1 and arr2, the task is to calculate the product of the maximum element of the first array arr1, and minimum element of the second array arr2.Examples :Input : arr1[] = [5, 7, 9, 3, 6, 2], arr2[] = [1, 2, 6, 1, 9]

#### Examples

##### Example 1

- **Output:**
```text
9
```
- **Explanation:** The max in arr1 is 9. The min element in arr2 is 1. The product is 9*1 = 9.

##### Example 2

- **Input:**
```text
arr1[] = [0, 0, 0, 0], arr2[] = [1, 1, 2]Output : 0
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-12 00:31:20
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    int minMaxProduct(vector<int> &arr1, vector<int> &arr2) {
        // code here
        int n1=arr1.size();
        int n2=arr2.size();
        int max=arr1[0];
        for(int i=1;i<n1;i++){
            if(arr1[i]>max){
                max=arr1[i];
            }
        }
        int min2=arr2[0];
        for(int i=1;i<n2;i++){
            if(arr2[i]<min2){
                min2=arr2[i];
            }
        }
        return (max*min2);
    }
};
```

*Generated on: 12/12/2026, 12:32:39 AM*