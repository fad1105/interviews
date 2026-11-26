```
#include <bits/stdc++.h>
using namespace std;

/**
 * arry len of N  o to n-1
 * 
 * 5 
 * o to 5 
 * duplicate element
 * 
 * print number dulication
 * 
 * 
 * [1,2,2,3,4,1]
 * 

brute force

Output 2, 1

unorderd_map<int,freq> 

O(N)
O(N)


0 N-1

store the frequencey 

1 
2 

1,2,2,3,4,1
0 1 2 3 4 5 
2 1
2 1 
2 1 2 3 4 1


2->0
1 -> 5 

2 , 1




0 5 
2 1

xor 

2 1 2 3 4 1
0 1 2 3 4 5 


1ll << nums[i]


O(N)
const 











*/




int main() {
	// your code goes here
    int n, temp ; 
    cin >> n ; 
    bitset<1000> seen ; 
    bitset<1000> duplicate ; 
    for ( int i = 0 ; i <n ; i++) { 
        cin >> temp ; 
        
        if ( !seen[temp]) { 
            seen[temp] = 1;
        }
        else { 
            if(!duplicate[temp]) { 
                cout << temp << " " ; 
                duplicate[temp] = 1 ; 
            }
        }
    }
}

```

### Feedback

- fix intro with little detail product
- explain the feature better 
	- find other contribution as well 
- DSA explain the brute better and best and understand the hint better 