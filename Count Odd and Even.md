## 01. Count Odd and Even

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-odd-even/1?source=explore)

### Problem Description

**Task:** Given an array arr[] of positive integers. The task is to return the count of the number of odd and even elements in the array.Note: Return two elements where the first one in the count of odd & second one is the count of even.Examples:Input: arr[] = [1, 2, 3, 4, 5]

#### Examples

##### Example 1

- **Output:**
```text
2 0Explanation: There are 2 odd elements (1, 1) and no even elements.
```
- **Explanation:** There are 3 odd elements (1, 3, 5) and 2 even elements (2 and 4).Input: arr[] = [1, 1]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 14:15:09
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    pair<int, int> countOddEven(vector<int> &arr) {
        // code here
        int odd=0;
        int even=0;
        int n=arr.size();
        for(int i=0;i<n;i++){
            if(arr[i]%2==1){
                odd++;
            } else {
                even++;
            }
        }
        return {odd,even};
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2019-07-29 12:23:51
- **Status:** Correct
- **Marks:** -

```cpp
//e474ba6d530f73cd79d2ae0f68238091__C3
47.11.27.217
/*This is a function problem.You only need to complete the function given below*/
//User function Template for C++
/*Function to count even and odd elements in the array
* arr : Array with its elements
* sizeof_array : number of array elements
* countOdd : variable to count number of odd elements
* countEven : variable to count number of even elements
*/
void countOddEven(int arr[], int n)
{
    int count=0;
   for(int i=0;i<n;i++)
   {
       if(arr[i]%2==0)
       count++;
   }
   
   cout<<n-count<<" "<<count<<endl;
    
}
```

*Generated on: 12/11/2026, 2:15:44 PM*