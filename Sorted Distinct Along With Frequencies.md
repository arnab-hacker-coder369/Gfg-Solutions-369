## 01. Sorted Distinct Along With Frequencies

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sorted-frequency/1)

### Problem Description

**Task:** You are given an integer array arr[]. You need to return the distinct elements of array in increasing order along with their frequencies.Examples:Input: arr[] = [3, 3, 2, 2, 1, 4]

#### Examples

##### Example 1

- **Output:**
```text
[[10 1], [20 1], [30 1]]
```
- **Explanation:** All elements appear once only.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 02:20:00
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<vector<int>> freqSorted(vector<int>& arr) {
        // code here
        int n=arr.size();
        int count=1;
        vector<vector<int>>ans;
        sort(arr.begin(),arr.end());
        for(int i=1;i<n;i++){
            if(arr[i]==arr[i-1]){
                count++;
            } else {
                ans.push_back({arr[i-1],count});
                count=1;
            }
        }
        ans.push_back({arr[n-1],count});
        return ans;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-11 02:13:05
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    vector<vector<int>> freqSorted(vector<int>& arr) {
        // code here
        int n=arr.size();
        sort(arr.begin(),arr.end());
        vector<vector<int>>ans;
        int count=1;
        for(int i=1;i<n;i++){
            if(arr[i]==arr[i-1]){
                count++;
            } else {
                ans.push_back({arr[i-1],count});
                count=1;
              }   
            }
        ans.push_back({arr[n - 1], count});

       return ans;
    }
};
```

*Generated on: 12/11/2026, 2:20:34 AM*