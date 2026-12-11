## 01. Sum Except First and Last

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/max-length-chain/1?source=explore)

### Problem Description

**Task:** Given an array arr of numbers. Return the sum of all the elements except the first and last elements.Examples:Input: arr[] = [5, 24, 39, 60, 15, 28, 27, 40, 50, 90]

#### Examples

##### Example 1

- **Output:**
```text
283
```
- **Explanation:** The sum of all the elements except the first and last element is 283.

##### Example 2

- **Input:**
```text
arr[] = [5, 10, 1, 11]
```
- **Output:**
```text
11
```
- **Explanation:** The sum of all the elements except the first and last element is 11.

##### Example 3

- **Input:**
```text
arr[] = [5, 10]
```
- **Output:**
```text
0
```
- **Explanation:** The sum of all the elements except the first and last element is 0.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (5)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 22:10:39
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int sumExceptFirstLast(vector<int>& arr) {
        // code here
        int n=arr.size();
        int sum=0;
        for(int i=1;i<n-1;i++){
            sum+=arr[i];
        }
        return sum;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2021-12-16 00:45:32
- **Status:** Correct
- **Marks:** 0

```cpp
/*
The structure to use is as follows
struct val{
	int first;
	int second;
};*/

/*You are required to complete this method*/


bool comp(struct val a,struct val b){
    if(a.first<b.first)
        return true;
    if(a.first==b.first)
        return a.second==b.second;
    return false;
}




int maxChainLen(struct val p[],int n)
{
    sort(p,p+n,comp);
    
    int dp[n];
    int ans=1;
    dp[0]=1;
    for(int i=1;i<n;i++){
        dp[i]=1;
        for(int j=0;j<i;j++){
            if(p[i].first>p[j].second)
                dp[i]=max(dp[i],dp[j]+1);
        }
        
        ans=max(ans,dp[i]);
    }
    return ans;
}
```

#### Solution 3 (C++)

- **Submitted:** 2021-03-30 19:09:12
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
#include <bits/stdc++.h>
using namespace std;

struct val{
	int first;
	int second;
};



int maxChainLen(struct val p[],int n);
int main() {
	// your code goes here
	int t;
	cin>>t;
	while(t--)
	{
		int n;
		cin>>n;
		val p[n];
		for(int i=0;i<n;i++)
		{
			cin>>p[i].first>>p[i].second;
		}
		
		cout<<maxChainLen(p,n)<<endl;
	}
	return 0;
}// } Driver Code Ends


/*
The structure to use is as follows
struct val{
	int first;
	int second;
};*/

/*You are required to complete this method*/

bool comp(struct val a,struct val b){
    return a.first<b.first;
}


int maxChainLen(struct val p[],int n)
{
    sort(p,p+n,comp);
    int dp[n];
    for(int i=0;i<n;i++)
        dp[i]=1;
    int m=1;
    for(int i=1;i<n;i++){
        for(int j=i-1;j>=0;j--)
            if(p[j].second<p[i].first)
                dp[i]=max(dp[j]+1,dp[i]);
        // cout<<dp[i]<<endl;
        m=max(dp[i],m);
    }
    return m;
}
```

#### Solution 4 (C++)

- **Submitted:** 2021-03-30 19:07:06
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
#include <bits/stdc++.h>
using namespace std;

struct val{
	int first;
	int second;
};



int maxChainLen(struct val p[],int n);
int main() {
	// your code goes here
	int t;
	cin>>t;
	while(t--)
	{
		int n;
		cin>>n;
		val p[n];
		for(int i=0;i<n;i++)
		{
			cin>>p[i].first>>p[i].second;
		}
		
		cout<<maxChainLen(p,n)<<endl;
	}
	return 0;
}// } Driver Code Ends


/*
The structure to use is as follows
struct val{
	int first;
	int second;
};*/

/*You are required to complete this method*/

bool comp(struct val a,struct val b){
    return a.second<b.second;
}


int maxChainLen(struct val p[],int n)
{
    sort(p,p+n,comp);
    int dp[n];
    for(int i=0;i<n;i++)
        dp[i]=1;
    int m=1;
    for(int i=1;i<n;i++){
        for(int j=i-1;j>=0;j--)
            if(p[j].second<p[i].first)
                dp[i]=max(dp[j]+1,dp[i]);
        // cout<<dp[i]<<endl;
        m=max(dp[i],m);
    }
    return m;
}
```

#### Solution 5 (C++)

- **Submitted:** 2020-05-07 14:00:55
- **Status:** Correct
- **Marks:** -

```cpp
// { Driver Code Starts
#include <bits/stdc++.h>
using namespace std;

struct val{
	int first;
	int second;
};



int maxChainLen(struct val p[],int n);
int main() {
	// your code goes here
	int t;
	cin>>t;
	while(t--)
	{
		int n;
		cin>>n;
		val p[n];
		for(int i=0;i<n;i++)
		{
			cin>>p[i].first>>p[i].second;
		}
		
		cout<<maxChainLen(p,n)<<endl;
	}
	return 0;
}// } Driver Code Ends


/*
The structure to use is as follows
struct val{
	int first;
	int second;
};*/

/*You are required to complete this method*/
bool comp(struct val a,struct val b){
    if(a.second<=b.second)
        return true;
    else
        return false;
}
int maxChainLen(struct val p[],int n)
{
    int ans=1;
    sort(p,p+n,comp);
vector<int>dp(n,1);
//cout<<p[0].first<<" "<<p[0].second<<endl;
for(int i=1;i<n;i++){
    //cout<<p[i].first<<" "<<p[i].second<<endl;
    for(int j=0;j<i;j++){
        if(p[j].second<p[i].first)
            dp[i]=max(dp[i],dp[j]+1);
    }
    ans=max(ans,dp[i]);
}
return ans;
}
```

*Generated on: 12/11/2026, 10:23:08 PM*