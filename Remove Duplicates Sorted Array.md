## 01. Remove Duplicates Sorted Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/remove-duplicate-elements-from-sorted-array/1)

### Problem Description

**Task:** You are given a sorted array arr[] containing positive integers. Your task is to remove all duplicate elements from this array such that each element appears only once. Return an array containing these distinct elements in the same order as they appeared.Examples :Input: arr[] = [2, 2, 2, 2, 2]

#### Examples

##### Example 1

- **Output:**
```text
[2]
```
- **Explanation:** After removing all the duplicates only one instance of 2 will remain i.e. [2] so modified array will contains 2 at first position and you should return array containing [2] after modifying the array.

##### Example 2

- **Input:**
```text
arr[] = [1, 2, 4]
```
- **Output:**
```text
[1, 2, 4]Explanation: As the array does not contain any duplicates so you should return [1, 2, 4].
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-08 01:49:19
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> removeDuplicates(vector<int> &arr) {
        // code here
        int n=arr.size();
        vector<int>ans;
        ans.push_back(arr[0]);
        for(int i=1;i<n;i++){
            if(arr[i]!=arr[i-1]){
                ans.push_back(arr[i]);
            }
        }
        return ans;
    }
};
```

*Generated on: 12/8/2026, 1:49:52 AM*