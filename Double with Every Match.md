## 01. Double with Every Match

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/doubling-the-value4859/1)

### Problem Description

**Task:** Given an array arr and an integer b, traverse the array (from the beginning) and if the element in array is b, double b and continue traversal. Find the value of b after the complete traversal.Examples :Input: b = 2, arr[] = [1, 2, 3, 4, 8]

#### Examples

##### Example 1

- **Output:**
```text
16
```
- **Explanation:** b is initially 2. We get 2 at the 1st index, hence b becomes 4. Next, we get b 3rd time, hence b becomes 8. Next, we get b 4th time, hence b becomes 16.

##### Example 2

- **Input:**
```text
b = 3, arr[] = [1, 2, 3, 4, 8]
```
- **Output:**
```text
6
```
- **Explanation:** b is initially 3. We get 3 2nd time, hence b becomes 6.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-14 00:03:48
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    int solve(int b, vector<int> &arr) {
        // code here.
        int n=arr.size();
        for(int i=0;i<n;i++){
            if(arr[i]==b){
                b=b*2;
            }
        }
        return b;
    }
};
```

*Generated on: 12/14/2026, 12:03:53 AM*