
```cpp
#include <bits/stdc++.h>
using namespace std;


int longestUniqueStreak(vector<int> arr) { 
    int n = arr.size() ; 
    int left = 0 , right = 0 ; 
    int maxLength = 0 ; 
    unordered_map<int,int> freq ; 
    
    while ( right < n) { 
        
        if ( freq.count(arr[right])) { 
            while(left < n && arr[left] != arr[right]) { 
                freq.erase(arr[left]) ; 
                left++;
            }
            left++;
        }
        
        freq[arr[right]] = right ; 
        maxLength = max(maxLength,right-left+1) ; 
        right++; 
    }
    return maxLength ; 
}

/*
3 

3, 0 mx = 1 
4, 1 mx = 2 
1, 2 mx = 3 left = 0 
3, 3 mc = 3 
5, 4 mx = 4 left = 1 
1, 5 mx = 3 left = 3

80 
api x
 
*/

int main() {
	// your code goes here
	vector<int> arr ; 
	int n ; 
	cin >> n ; 
	for (int i =0 ;i < n ;i++) { 
	    int element ; 
	    cin >> element ; 
	    arr.push_back(element);
	}
    cout << longestUniqueStreak(arr);
}

```