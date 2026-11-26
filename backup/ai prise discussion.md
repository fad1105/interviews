	

N location
positions[] ---> sorted

```
positions = [1, 2, 4, 8, 9]
                   
K = 3
```

1, 2, 4, 1

1 4 8 
3, 4 , 1


brute force
```
max_distance = 0 
generating subset 
min distance

```


```cpp

bool isPossible(vector<int>& arr, int mid , int k ) { 
	int n = arr.size() ; 
	auto start = arr.begin();
	int minDist = arr[n-1] - arr[0] ; 
	k--;
	while(k!= 0 && start !=arr.end())
	{

		auto next = lower_bound(start,arr.end(),*start+mid) ; 
		
		if ( next != arr.end()) { 
			int currentDist = next - start ; 
			minDist = min(minDist, currentDist ) ; 
		}
		start = next ; 
		k--;
	}
	return minDist < mid ; 
}

int minDistance(vector<int>& arr, int k ) { 
	int n = arr.size() ; 
	int minDistance = 0 ; 
	int low = 1 ; 
	int high = arr[n-1] - arr[0] ; 
	while ( low < high) {
		mid = low + ( high - low) / 2 ;
		if(isPossible(arr,mid,k)) { 
			high = mid -1 ; 
		}
		else { 
			low = mid + 1 ;
		} 
	}
}

```


pre approved loan management

