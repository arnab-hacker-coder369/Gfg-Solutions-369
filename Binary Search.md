## 01. Binary Search

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/who-will-win-1587115621/1)

### Problem Description

**Task:** Given a sorted array arr[] of distinct integers and an integer k, return the 0-based index of k if it is present in the array. Otherwise, return -1.Examples:Input: arr[] = [1, 2, 3, 4, 6], k = 6

#### Examples

##### Example 1

- **Output:**
```text
-1
```
- **Explanation:** 3 is not present in the array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (5)

#### Solution 1 (C++)

- **Submitted:** 2026-12-13 16:03:36
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int binarySearch(vector<int>& arr, int x) {
        // code here
        int low=0;int high=arr.size()-1;
        while(low<=high){
            int mid=(low+high)/2;
            if(arr[mid]>x){
                high=mid-1;
            } else if(arr[mid]<x){
                low=mid+1;
            } else {
                return mid;
            }
        }
        return -1;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-11-12 19:00:41
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution{
    public:
    int binarySearch(vector<int>&arr,int k){
        int low=0,high=arr.size()-1;
        while(low<=high){
         int mid=(low+high)/2;
        if(arr[mid]==k) return mid;
        else if(arr[mid]>k) high=mid-1;
        else low=mid+1;
        }
        return -1;
    }
    
};
```

#### Solution 3 (C++)

- **Submitted:** 2026-11-12 18:45:44
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int binarySearch(vector<int>& arr, int k) {
        // code here
        int low=0,high=arr.size()-1;
        while(low<=high){
        int mid=(low+high)/2;
        if(arr[mid]==k) return mid;
        else if(arr[mid]>k) high=mid-1;
        else low=mid+1;
    }
    return -1;}
};
```

#### Solution 4 (C++)

- **Submitted:** 2020-03-12 00:47:24
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
#include <bits/stdc++.h> 
using namespace std;


 // } Driver Code Ends
// Function to find element in sorted array
// arr: input array
// n: size of array
// x: element to be searched
int searchInSorted(int arr[], int n, int x) 
{
    int mid,first=0,last=n-1;
    while(first<=last)
    {
        mid=first+((last-first)/2);
        if(arr[mid]==x)
            return 1;
        else if(arr[mid]>x)
            last=mid-1;
        else
            first=mid+1;
    }
    return -1;

   // Your code here
   
}

// { Driver Code Starts.


int main(void) 
{ 
    
    int t;
    cin >> t;
    while(t--){
        int n, k;
        cin >> n >> k;
        
        int arr[n];
        
        for(int i = 0;i<n;i++){
            cin >> arr[i];
        }
        
        cout << searchInSorted(arr, n, k) << endl;

    }

	return 0; 
} 
  // } Driver Code Ends
```

#### Solution 5 (C++)

- **Submitted:** 2020-03-12 00:47:02
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
#include <bits/stdc++.h> 
using namespace std;


 // } Driver Code Ends
// Function to find element in sorted array
// arr: input array
// n: size of array
// x: element to be searched
int searchInSorted(int arr[], int n, int x) 
{
    int mid,first=0,last=n-1;
    while(first<=last)
    {
        mid=first+((last-first)/2);
        if(arr[mid]==x)
            return 1;
        else if(arr[mid]>x)
            last=mid-1;
        else
            first=mid+1;
    }
    return -1;

   // Your code here
   
}

// { Driver Code Starts.


int main(void) 
{ 
    
    int t;
    cin >> t;
    while(t--){
        int n, k;
        cin >> n >> k;
        
        int arr[n];
        
        for(int i = 0;i<n;i++){
            cin >> arr[i];
        }
        
        cout << searchInSorted(arr, n, k) << endl;

    }

	return 0; 
} 
  // } Driver Code Ends
```

*Generated on: 12/13/2026, 4:04:19 PM*