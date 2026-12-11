## 01. Array Insert at Index

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/array-insert-at-index/1?source=explore)

### Problem Description

**Task:** Given an array arr(0-based index) and two positive integer index and val. You need to insert an val at given index.Examples:Input: arr[] = [1, 2, 3, 4, 5], index = 5, val = 90Output: 1 2 3 4 5 90

#### Examples

##### Example 1

- **Output:**
```text
[1, 2, 90, 3, 4, 5]
```
- **Explanation:** 90 is inserted at index 2(0-based indexing). After inserting, array elements are like [1, 2, 90, 3, 4, 5].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (5)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 14:46:24
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    void insertAtIndex(vector<int> &arr, int index, int val) {
        // code here
        arr.insert(arr.begin()+index,val);
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2024-02-26 19:19:19
- **Status:** Correct
- **Marks:** 0

```cpp
//User function Template for C

    // You need to insert the given element at the given index. 
    // After inserting the elements at index, elements
    // from index onward should be shifted one position ahead
    // You may assume that the array already has sizeOfArray - 1
    // elements.
    void insertAtIndex(int arr[], int s, int index, int element)
    {
        //Your code here
        for(int i = s; i> index ; i--) {
            arr[i] = arr[i-1];
        }
        arr[index] = element;
    }
```

#### Solution 3 (C++)

- **Submitted:** 2021-07-09 10:27:03
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
//Initial Template for Java

import java.io.*;
import java.util.*;

class Array {
	
	public static void main (String[] args) {
		Scanner sc = new Scanner(System.in);
		
		//Input testcases
		int testcases = sc.nextInt();
		while(testcases-- > 0)
		{
		    //input size of Array
		    int sizeOfArray = sc.nextInt();
		    int arr[] = new int[sizeOfArray];
		    
		    //input elements in the Array
		    for(int i = 0; i < sizeOfArray-1; i++)
		    {
		        int x;
		        x = sc.nextInt();
		        arr[i] = x;
		    }
		    
		    //input index
		    int index = sc.nextInt();
		    //input element
		    int element = sc.nextInt();
		    
		    Solution obj = new Solution();
		    
		    //calling insertAtIndex() function
		    obj.insertAtIndex(arr,sizeOfArray,index,element);
		    
		    //Printing the array for verification
		    for(int i = 0; i < sizeOfArray;i++)
		    {
		        System.out.print(arr[i] + " ");
		        
		    }
		    
		    System.out.println();
		}
	}
}


// } Driver Code Ends


//User function Template for Java

//Complete this function, Geeks
class Solution
{
    // You need to insert the given element at the given index. 
    // After inserting the elements at index, elements
    // from index onward should be shifted one position ahead
    // You may assume that the array already has sizeOfArray - 1
    // elements.
    public void insertAtIndex(int arr[],int sizeOfArray,int index,int element)
    {
        if(index!=sizeOfArray-1){
            for(int i=sizeOfArray-1;i>index;i--){
                arr[i]=arr[i-1];
            }
        }
        arr[index]=element;
    }
     


}
```

#### Solution 4 (C++)

- **Submitted:** 2020-03-01 21:52:00
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
//Initial Template for C++


#include <bits/stdc++.h>
using namespace std;

void insertAtIndex(int arr[],int sizeOfArray,int index,int element);

 // } Driver Code Ends
//User function Template for C++

// You need to insert the given element at the given index. 
// After inserting the elements at index, elements
// from index onward should be shifted one position ahead
// You may assume that the array already has sizeOfArray - 1
// elements.
void insertAtIndex(int arr[], int sizeOfArray, int index, int element)
{
    for(int i=sizeOfArray-1;i>index;i--)
    {
        arr[i]=arr[i-1];
    }//Your code here
    arr[index]=element;
    
}


// { Driver Code Starts.

int main() {
    int t;
    cin>>t;//Input testcases
    while(t--)
    {
        int sizeOfArray; 
        cin>>sizeOfArray;
        
        int arr[sizeOfArray];
        for(int i=0;i<sizeOfArray-1;i++)
        cin>>arr[i];
        
        int index;
        cin>>index;
        int element;
        cin>>element;
        
        insertAtIndex(arr,sizeOfArray,index,element); //Complete this function
        
        for(int i=0;i<sizeOfArray;i++)//Printing the array for verification
        cout<<arr[i]<<" ";
        
        cout<<endl;
        
    }
    
	return 0;
}  // } Driver Code Ends
```

#### Solution 5 (C++)

- **Submitted:** 2020-03-01 21:49:42
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
//Initial Template for C++


#include <bits/stdc++.h>
using namespace std;

void insertAtIndex(int arr[],int sizeOfArray,int index,int element);

 // } Driver Code Ends
//User function Template for C++

// You need to insert the given element at the given index. 
// After inserting the elements at index, elements
// from index onward should be shifted one position ahead
// You may assume that the array already has sizeOfArray - 1
// elements.
void insertAtIndex(int arr[], int sizeOfArray, int index, int element)
{
    swap(arr[index],arr[sizeOfArray-1]);
    arr[index]=element;
    for(int i=index+1;i<sizeOfArray;i++)
    {
        swap(arr[i],arr[sizeOfArray-1]);
    }//Your code here
    
    
}


// { Driver Code Starts.

int main() {
    int t;
    cin>>t;//Input testcases
    while(t--)
    {
        int sizeOfArray; 
        cin>>sizeOfArray;
        
        int arr[sizeOfArray];
        for(int i=0;i<sizeOfArray-1;i++)
        cin>>arr[i];
        
        int index;
        cin>>index;
        int element;
        cin>>element;
        
        insertAtIndex(arr,sizeOfArray,index,element); //Complete this function
        
        for(int i=0;i<sizeOfArray;i++)//Printing the array for verification
        cout<<arr[i]<<" ";
        
        cout<<endl;
        
    }
    
	return 0;
}  // } Driver Code Ends
```

*Generated on: 12/11/2026, 2:47:26 PM*