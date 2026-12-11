## 01. 📊 ArrayList Insert at End - The Foundation of Dynamic Data Structures

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/array-insert-at-end/1?source=explore)

### Problem Description

**Task:** Given an array arr[] that is not completely filled and a value val, you have to insert the value at the end of the array.Examples :Input: arr[] = [1, 2, 3, 4, 5], val = 90

#### Examples

##### Example 1

- **Output:**
```text
[1, 2, 3, 50]
```
- **Explanation:** After inserting 50 at the end, we have array elements as 1 2 3 50.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (5)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 22:21:23
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    void insertAtEnd(vector<int> &arr, int val) {
        // code here
          int n=arr.size();
          arr.push_back(val);
        }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-11 22:20:32
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    void insertAtEnd(vector<int> &arr, int val) {
        // code here
          int n=arr.size();
          arr.push_back(0);
          arr[n]=val; 
        }
};
```

#### Solution 3 (C++)

- **Submitted:** 2024-05-28 13:37:21
- **Status:** Correct
- **Marks:** 0

```cpp
//User function Template for C


// You only need to insert the given element at 
// the end, i.e., at index sizeOfArray - 1. You may 
// assume that the array already has sizeOfArray - 1
// elements. 
void insertAtEnd(int arr[],int s,int ele)
{
    //Your code here
    arr[s-1] = ele;
}
```

#### Solution 4 (C++)

- **Submitted:** 2024-02-26 19:02:35
- **Status:** Correct
- **Marks:** 0

```cpp
//User function Template for C


// You only need to insert the given element at 
// the end, i.e., at index sizeOfArray - 1. You may 
// assume that the array already has sizeOfArray - 1
// elements. 
void insertAtEnd(int arr[],int s,int ele)
{
    //Your code here
    arr[s-1] = ele;
}
```

#### Solution 5 (C++)

- **Submitted:** 2021-07-09 09:48:29
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
//Initial Template for Java


/*package whatever //do not write package name here */

import java.io.*;
import java.util.*;
class Array {
	public static void main (String[] args) {
		Scanner sc=new Scanner(System.in);
		
		//taking testcases
		int testcases=sc.nextInt();
		while(testcases-->0)
		{
		    //input size of Array
		    int sizeOfArray=sc.nextInt();
		    
		    int arr[]=new int[sizeOfArray];
		    
		    //inserting elements in the array
		    for(int i=0;i<sizeOfArray-1;i++)
		    {
		        int x;
		        x=sc.nextInt();
		        arr[i]=x;
		    }
		    
		    //input element to be inserted
		    int element=sc.nextInt();
		    
		    Insert obj=new Insert();
		    
		    //calling insertAtEnd() function
		    obj.insertAtEnd(arr,sizeOfArray,element);
		    
		    //printing the elements of the array
		    for(int i=0;i<sizeOfArray;i++)
		    {
		        System.out.print(arr[i]+" ");
		        
		    }
		    
		    System.out.println();
		}
	}
}



 // } Driver Code Ends
//User function Template for Java

class Insert
{
    // You only need to insert the given element at 
    // the end, i.e., at index sizeOfArray - 1. You may 
    // assume that the array already has sizeOfArray - 1
    // elements. 
    public void insertAtEnd(int arr[],int n,int element)
    {
        arr[n-1]=element;
    }
}

// { Driver Code Starts.

  // } Driver Code Ends
```

*Generated on: 12/11/2026, 10:22:15 PM*