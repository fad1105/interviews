
buy and sell stock ( 6 ve)
2 and 3 


You are given an array prices where prices[i] is the price of a given stock on the ith day.

You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.

Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

 

Example 1:

Input: prices = [7,1,5,3,6,4]
Output: 5
Explanation: Buy on day 2 (price = 1) and sell on day 5 (price = 6), profit = 6-1 = 5.
Note that buying on day 2 and selling on day 1 is not allowed because you must buy before you sell.
Example 2:

Input: prices = [7,6,4,3,1]
Output: 0
Explanation: In this case, no transactions are done and the max profit = 0.
 

Constraints:

1 <= prices.length <= 105
0 <= prices[i] <= 104


for i -> n 
	for j = i+1 -> n 

4 --> 
6 --> 3 


min ellement array 

 [7,1,5,3,6,4]
 7, 1 , 1, 1, 1, 1 

```
 
```


next smaller elemetn logic 

---
```
#include <bits/stdc++.h>
using namespace std;


int maxProfit(vector<int> arr) { 
    int n = arr.size() ; 
    vector<int> minElementArr(n+1,INT_MAX) ; 
    for ( int i =0 ; i < n ;i++ ) { 
        minElementArr[i+1] = min(arr[i],minElementArr[i]) ; 
    }
    int maxProfit = 0 ; 
    for ( int i = n -1 ; i>=0 ;i-- ) {
        maxProfit = max(maxProfit,arr[i]-minElementArr[i]) ; 
    }
    return maxProfit ; 
}


int main() {
	// your code goes here
    int n  ; 
    cin >> n ; 
    vector<int> arr(n) ; 
    for ( int i = 0 ; i < n ; i++ ) { 
        cin >> arr[i] ; 
    }
    cout << maxProfit(arr) << endl ; 
}

```



You are given an array prices where prices[i] is the price of a given stock on the ith day.

Find the maximum profit you can achieve. You may complete at most two transactions.

Note: You may not engage in multiple transactions simultaneously (i.e., you must sell the stock before you buy again).

 

Example 1:

Input: prices = [3,3,5,0,0,3,1,4]
Output: 6
Explanation: Buy on day 4 (price = 0) and sell on day 6 (price = 3), profit = 3-0 = 3.
Then buy on day 7 (price = 1) and sell on day 8 (price = 4), profit = 4-1 = 3.
Example 2:

Input: prices = [1,2,3,4,5]
Output: 4
Explanation: Buy on day 1 (price = 1) and sell on day 5 (price = 5), profit = 5-1 = 4.
Note that you cannot buy on day 1, buy on day 2 and sell them later, as you are engaging multiple transactions at the same time. You must sell before buying again.
Example 3:

Input: prices = [7,6,4,3,1]
Output: 0
Explanation: In this case, no transaction is done, i.e. max profit = 0.
 

Constraints:

1 <= prices.length <= 10
0 <= prices[i] <= 105


3,3,5,0,0,3,1,4
brute force 

only single traction

two traction 

for ( i -> n) // buy
	for ( j -> n )
			for ( k -> n )
					for(z -> n )

o(n^4)


maxProfit(bool isbought, buytheday, transcation,)
