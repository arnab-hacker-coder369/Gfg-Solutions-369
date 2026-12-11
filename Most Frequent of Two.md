## 01. Most Frequent of Two

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/who-has-the-majority/1?source=explore)

### Problem Description

**Task:** Given an array arr[] and two elements x and y, return the element that occurs more frequently. If both elements have the same frequency, return the smaller one.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [1, 1, 2, 2, 3, 3, 4, 4, 4, 4, 5], x = 4, y = 5Output: 4
```
- **Explanation:** frequency of 4 is 4.frequency of 5 is 1.Since 4 > 1 so return 4

##### Example 2

- **Input:**
```text
arr[] = [1, 2, 3, 4, 5, 6, 7, 8], x = 1, y = 7
```
- **Output:**
```text
1
```
- **Explanation:** frequency of 1 is 1.frequency of 7 is 1.Since 1 < 7, return 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (4)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 15:24:57
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int moreFrequent(vector<int>& arr, int x, int y) {
        // code here
        int n=arr.size();
        int count1=0;
        int count2=0;
        for(int i=0;i<n;i++){
            if(arr[i]==x){
                count1++;
            } else if(arr[i]==y) {
                count2++;
            } 
        }
        
        if (count1 > count2) {
            return x;
        } else if (count2 > count1) {
            return y;
        } else {
            return min(x, y); // Tie-breaker: return the smaller element
        }
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2021-07-09 11:01:55
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
// Initial Template for Java

import java.io.*;
import java.util.*;

class Array {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int t = sc.nextInt(); // input testcases

        while (t-- > 0) // Loop until we exhaust all testcases
        {
            int n = sc.nextInt(); // Input size of array n
            int arr[] = new int[n]; // Declaring the array
            for (int i = 0; i < n; i++) {
                int x = sc.nextInt();
                arr[i] = x; // Assigning elements to array
            }

            int x = sc.nextInt(); // Input x
            int y = sc.nextInt(); // Input y

            Solution obj = new Solution(); // object to call the function
            System.out.println(
                obj.majorityWins(arr, n, x, y)); // The functions you complete
        }
    }
}
// } Driver Code Ends


// User function Template for Java

class Solution {
    // Function to find element with more appearances between two elements in an
    // array.
    public int majorityWins(int arr[], int n, int x, int y) {
        int num1=0;
        int num2=0;
        for(int i=0;i<n;i++){
            if(arr[i]==x){
                num1++;
            }
        if(arr[i]==y){
            num2++;
           }
        }
        
        if(num1>num2)
            return x;
        else if(num1<num2)
            return y;
            else if (x>y)
            return y;
            else 
            return x;
        
    }
}
```

#### Solution 3 (C++)

- **Submitted:** 2020-03-02 00:26:11
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
//Initial Template for C++

#include <bits/stdc++.h>
using namespace std;

int majorityWins(int arr[], int n, int x,int y);

 // } Driver Code Ends
//User function Template for C++

/*Geeks, you have to complete this function*/

int majorityWins(int arr[], int n, int x,int y)
{
    int count_x=0;//counter to count frequency of x
    int count_y=0;//counter to count frequency of y
    for(int i=0;i<n;i++)
    {
        if(arr[i]==x)
            count_x++;
        if(arr[i]==y)
            count_y++;
    }
    
    
    if(count_x>count_y)
        return x;//Complete this
    else if(count_y>count_x)
        return y;//Complete this
    else
    {
        if(x>=y)
            return y;
        else
            return x;
    }
    //Complete this
    
}

// { Driver Code Starts.

int main() {
    
    int t; //Testcases
    cin>>t; // Input the testcases
    while(t--) //Until all testcases are exhausted
    {
        int n; //Size of array
        cin>>n; //Input the size
        int arr[n]; //Declaring array of size n
        for(int i=0;i<n;i++) // Running a loop to input all elements of arr
        cin>>arr[i];
        
        int x,y; //declare x and y
        cin>>x>>y; // input x and y
        cout << majorityWins(arr,n,x,y) << endl; //calling the function that you complete
        
    }
    
	return 0;
}  // } Driver Code Ends
```

#### Solution 4 (C++)

- **Submitted:** 2019-06-07 16:16:43
- **Status:** Correct
- **Marks:** -

```cpp
//4a68545c67dd2dd3d52c05c35ceb7ba5__C3
47.11.236.64
/*This is a function problem.You only need to complete the function given below*/
//User function Template for C++
/*Geeks, you have to complete this function*/
int majorityWins(int arr[], int n, int x,int y)
{
    int count1=0;//counter to count frequency of x
    int count2=0;//counter to count frequency of y
    for(int i=0;i<n;i++)
{
    if(arr[i]==x)\
    count1++;
    else if(arr[i]==y)
    count2++;
}    
   
    
    if(count1>count2)
    //Complete this
    return x;
    else if(count2>count1)
    //Complete this
    return y;
    else
    return min(x,y);
    //Complete this
    
}
```

*Generated on: 12/11/2026, 3:25:29 PM*