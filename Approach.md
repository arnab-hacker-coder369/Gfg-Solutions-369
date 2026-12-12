## 01. Approach

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-difference-1587115620/1)

### Problem Description

**Task:** Given an integer array arr[] of integers, the task is to find the maximum absolute difference between the nearest left smaller element and the nearest right smaller element of every element in array arr. If for any component of the arr, the nearest smaller element doesn't exist then consider it as 0.Examples :Input: arr[] = [2, 1, 8]

#### Examples

##### Example 1

- **Output:**
```text
4Explanation: left smaller array ls = [0, 2, 4, 4, 4, 7, 2], right smaller rs = [0, 3, 7, 3, 3, 3, 0]. Maximum Diff of abs(ls[i] - rs[i]) = abs(7 - 3) = 4
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-12 19:40:46
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int findMaxDiff(vector<int> &arr) {
        // code here
        int n=arr.size();
        vector<int>ls(n,0),rs(n,0);
        stack<int>s;
        for(int i=0;i<n;i++){
            while(!s.empty()&&s.top()>=arr[i]){
            s.pop();
            }
            ls[i]=s.empty()?0:s.top();
            s.push(arr[i]);
        }
    
    while(!s.empty()){ s.pop();}
    for(int i=n-1;i>=0;i--){
        while(!s.empty()&&arr[i]<=s.top()){
            s.pop();
        }
        rs[i]=s.empty()?0:s.top();
        s.push(arr[i]);
    }
        // 3. Maximum absolute difference
        int maxDiff = 0;
        for (int i = 0; i < n; i++) {
            maxDiff = max(maxDiff, abs(ls[i] - rs[i]));
        }

        return maxDiff;

    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2020-05-18 17:22:17
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
#include<bits/stdc++.h>
using namespace std;
 



int findMaxDiff(int [], int n);

int main()
{
   int t;
   cin>>t;
   while(t--)
   {
   	int n;
   	cin>>n;
   	int a[n];
   	for(int i=0;i<n;i++)
   	cin>>a[i];
   	cout<<findMaxDiff(a,n)<<endl;
   }
    return 0;
}


// } Driver Code Ends


/*You are required to complete this method */
int findMaxDiff(int arr[], int n)
{
  stack<int>s;
  int l[n];
  int r[n];
  for(int i=0;i<n;i++){
      while(!s.empty() && arr[s.top()]>arr[i]){
          r[s.top()]=arr[i];
          s.pop();
      }
      s.push(i);
  }
  while(!s.empty())
  {
        r[s.top()]=0;
        s.pop();
  }
  for(int i=n-1;i>=0;i--){
      while(!s.empty() && arr[s.top()]>arr[i]){
          l[s.top()]=arr[i];
          s.pop();
      }
      s.push(i);
  }
   while(!s.empty())
  {
        l[s.top()]=0;
        s.pop();
  }
  int m=INT_MIN;
  for(int i=0;i<n;i++){
      m=max(abs(r[i]-l[i]),m);
  }
  return m;
}
```

*Generated on: 12/12/2026, 7:41:38 PM*