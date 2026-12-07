## 01. Frequencies in a Limited Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/frequency-of-array-elements-1587115620/1)

### Problem Description

**Task:** Given an array arr[] containing positive integers. The elements in the array arr[] range from 1 to n (where n is the size of the array), and some numbers may be repeated or absent. Your have to count the frequency of all numbers in the range 1 to n and return an array of size n such that result[i] represents the frequency of the number i (1-based indexing).Examples:Input: arr[] = [2, 3, 2, 3, 5]

#### Examples

##### Example 1

- **Output:**
```text
[1]
```
- **Explanation:** We have: 1 occurring 1 time, and there are no other numbers between 1 and the size of the array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (5)

#### Solution 1 (C++)

- **Submitted:** 2026-12-07 15:16:58
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> frequencyCount(vector<int>& arr) {
        // code here
        int n=arr.size();
        vector<int>ans(n,0);
        for(int i=0;i<n;i++){
            ans[arr[i]-1]++;
        }
        return ans;
    }
 };
```

#### Solution 2 (C++)

- **Submitted:** 2024-03-03 23:40:57
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution{
    public:
    //Function to count the frequency of all elements from 1 to N in the array.
    void frequencyCount(vector<int>& arr,int n, int p)
    { 
        // code here
        if(p>n) 
            p = n;
        for(int i = 0; i<n; i++) {
            if(arr[i]>p || arr[i]<0) {
                arr[i] = 0;
            }
        }

        for(int i = 0;i<n;i++) {
            if((arr[i]%(p+1))>0) {
                //cout<<"Index : "<<arr[i]-1<<" "<<arr[arr[i]-1]<<" "<<arr[i]%(p+1)<<endl;
                arr[(arr[i]%(p+1))-1] += (p+1);
                //cout<<arr[arr[i]-1]<<" "<<arr[i]%(p+1)<<endl;
            }
        }

        for(int i = 0;i<n; i++){
            arr[i] = arr[i]/(p+1);
        }
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2020-03-06 16:19:17
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
#include<bits/stdc++.h> 
using namespace std; 


 // } Driver Code Ends
// Function to count frequencies of elements in the array
// arr: input array
// n: size of array
void printfrequency(int arr[], int n)
{ 
    vector<int>ar(n);
    for(int i=0;i<n;i++)
        ar[arr[i]-1]++;
    for(int i=0;i<n;i++)
        cout<<ar[i]<<" ";
        
        

	// Your code herre
	
} 



// { Driver Code Starts.

int main() 
{ 
	long long t;
	cin >> t;
	
	while(t--){
	    
	    int n;
	    cin >> n; // taking input size of array
	    
	    int arr[n];
	    
	    for(int i = 0;i<n;i++){
	        cin >> arr[i]; // input elements of array
	    }
	    
	    printfrequency(arr,n); // print frequency of elements 
	    cout << endl;
	}
	
	return 0; 
}  // } Driver Code Ends
```

#### Solution 4 (C++)

- **Submitted:** 2019-07-08 23:08:53
- **Status:** Correct
- **Marks:** -

```cpp
//2de6cd33fd4f5fbeeaa7140afa2473ea__C3
47.11.197.98
/*This is a function problem.You only need to complete the function given below*/
// Function to count frequencies of elements in the array
// arr: input array
// n: size of array
void printfrequency(int arr[], int n)
{ int index;
	for(int i=0;i<n;i++)
	{
	    if(arr[i]<=0)
	    continue;
	    else if(arr[i]>0)
	    {
	        index=arr[i]-1;
	        if(arr[index]>=0)
	        {swap(arr[i],arr[index]);
	        arr[index]=-1;
	        i--;}
	        else 
	        {
	            arr[index]--;
	            arr[i]=0;
	        }
	        
	    }
	}
	for(int i=0;i<n;i++)
	cout<<arr[i]*(-1)<<" ";
	
}
```

#### Solution 5 (C++)

- **Submitted:** 2019-07-08 22:56:38
- **Status:** Correct
- **Marks:** -

```cpp
//8b67f52f03db1c298f8b74f7b76f5948__C3
47.11.197.98
/*This is a function problem.You only need to complete the function given below*/
// Function to count frequencies of elements in the array
// arr: input array
// n: size of array
void printfrequency(int arr[], int n,int m=0)
{ 
vector<int>x(n,0);
for(int i=0;i<n;i++)
x[arr[i]-1]++;
for(int i=0;i<n;i++)
	cout<<x[i]<<" ";
}
```

*Generated on: 12/7/2026, 5:00:05 PM*