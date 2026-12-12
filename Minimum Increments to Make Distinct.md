## 01. Minimum Increments to Make Distinct

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/make-array-elements-unique--170645/1)

### Problem Description

**Task:** Given an integer array arr[ ], your task is to find the minimum number of increment operations required to make all the array elements unique. i.e. no value in the array should occur more than once. In one operation, a value can be incremented by 1 only.Note: The answer will always fit into a 32-bit integer.Examples :Input: arr[] = [3, 2, 1, 2, 1, 7]

#### Examples

##### Example 1

- **Output:**
```text
0
```
- **Explanation:** All elements are unique.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-12 17:28:33
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int minIncrements(vector<int>& arr) {
        // Code here
        int n=arr.size();
        sort(arr.begin(),arr.end());
        int count=0;
        int moves=0;
        for(int i=1;i<n;i++){
            if(arr[i]<=arr[i-1]){
                int target=arr[i-1]+1;
                moves+=target-arr[i];
                arr[i]=target;
            }
        }
        return moves;
    }
};
```

*Generated on: 12/12/2026, 5:40:45 PM*