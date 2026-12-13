## 01. Value Equal to Position

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/value-equal-to-index-value1330/1)

### Problem Description

**Task:** Given an array arr[], find the elements whose value is equal to the position where they appear.

> **Note:** There can be more than one element in the array which have the same value as its position. You need to include the position of every such element.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [15, 2, 45, 4, 7]
```
- **Output:**
```text
[2, 4]
```
- **Explanation:** Here, arr[2] = 2 exists here and arr[4] = 4 exists.

##### Example 2

- **Input:**
```text
arr[] = [1]
```
- **Output:**
```text
[1]
```
- **Explanation:** Here arr[1] = 1 exists.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-13 18:32:20
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> valEqualToPos(vector<int>& arr) {
        // code here
        int n=arr.size();
        vector<int>ans;
        for(int i=0;i<n;i++){
            if(arr[i]==(i+1)){
                ans.push_back(i+1);
            }
        }
        return ans;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2024-04-22 23:37:23
- **Status:** Correct
- **Marks:** 0

```cpp
//User function template for C++
class Solution{
public:

	vector<int> valueEqualToIndex(int arr[], int n) {
	    // code here
	    vector<int>ans;
	    for(int i = 0;i<n;i++) {
	        if(arr[i] == i+1) {
	            ans.push_back(arr[i]);
	        }
	    }
	    return ans;
	}
};
```

*Generated on: 12/13/2026, 6:33:58 PM*