## 01. Count Smaller in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-of-smaller-elements5947/1?source=explore)

### Problem Description

**Task:** Given an unsorted array arr[]. Find the count of elements less than or equal to the given element x.Examples:Input: x = 9, arr[] = [10, 1, 2, 8, 4, 5]

#### Examples

##### Example 1

- **Output:**
```text
4 Explanation: The 4 elements are 1, 2, 2 and 2.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 14:03:47
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int countOfElements(int x, vector<int> &arr) {
        // code here
        int n=arr.size();
        int count=0;
        for(int i=0;i<n;i++){
           if (arr[i]<=x){
               count++;
           }
        }
        return count;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-11 14:03:42
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    int countOfElements(int x, vector<int> &arr) {
        // code here
        int n=arr.size();
        int count=0;
        for(int i=0;i<n;i++){
           if (arr[i]<=x){
               count++;
           }
        }
        return count;
    }
};
```

*Generated on: 12/11/2026, 2:06:04 PM*