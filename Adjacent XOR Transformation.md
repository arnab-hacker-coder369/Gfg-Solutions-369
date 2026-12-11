## 01. Adjacent XOR Transformation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/game-with-nos3123/1?source=explore)

### Problem Description

**Task:** Given an array arr[] of size n, transform it according to the following rule:
For every index i from 0 to n - 2, replace arr[i] with arr[i] XOR arr[i + 1].
The last element has no next element, so it remains unchanged.
Return the resulting array after performing the transformation.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [10, 11, 1, 2, 3]
```
- **Output:**
```text
[1, 10, 3, 1, 3] At index 0, arr[0] xor arr[1] = 1. At index 1, arr[1] xor arr[2] = 10. At index 2, arr[2] xor arr[3] = 3. At index 2, arr[3] xor arr[4] = 1.At index 4, No element is left so, it will remain as it is. New Array will be [1, 10, 3, 1, 3].
```

##### Example 2

- **Input:**
```text
arr[] = [5, 9, 7, 6]
```
- **Output:**
```text
[12, 14, 1, 6] At index 0, arr[0] xor arr[1] = 12. At index 1, arr[1] xor arr[2] = 14. At index 2, arr[2] xor arr[3] = 1. At index 3, No element is left So, it will remain as it is. New Array will be [12, 14, 1, 6].
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 23:46:46
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> xorArray(vector<int>& arr) {
        // code here
        int n=arr.size();
        for(int i=0;i<n-1;i++){
            arr[i]=arr[i]^arr[i+1];
        }
        return arr;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-11 23:46:38
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> xorArray(vector<int>& arr) {
        // code here
        int n=arr.size();
        for(int i=0;i<n-1;i++){
            arr[i]=arr[i]^arr[i+1];
        }
        return arr;
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2021-11-23 15:24:49
- **Status:** Correct
- **Marks:** 1

```cpp
int* game_with_number(int arr[], int n)
{
    
    for (int i=0;i<n-1;i++){
        arr[i]=(arr[i]^arr[i+1]);
    }
    return arr;
}
```

*Generated on: 12/11/2026, 11:48:47 PM*