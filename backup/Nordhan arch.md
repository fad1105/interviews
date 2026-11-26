
write a python function to find the length of longest substring with out repeating characters

abcabcbb = 3 

brute force 
for 
			check 

O(N)


abcabcbb

abc a 

char : index 

O(n)
O(n)  ; all char unique


```python

def get_longest_substring(s: str) -> int: 
	
	n = len(s) 
	
	start = 0 
	end = 0
	
	unique_key: dict = {}
	
	max_len: int = 0 
	
	while ( end < n ):
		if unique_key.get(s[end]):
			
			while start < end and unique_key[s[start]] != s[end]:
				unique_key.pop()
				start += 1
			start += 1
		
		unique_key[s[end]] = end
		max_len = max(max_len, end - start + 1)
		end += 1
		
	
	return max_len
	
# abcabcbb 

abca

a: 0
b: 1
c: 2

start = 0
end: 3
a 

start = 1 
end = 3 



```


employees
---------
id 
name
dep_id
salary
 
 
find the 5th highest salary 



```sql

SELECT ID, MIN(SALARY)
FROM EMPLOYEE
ORDER BY SALARY DESC
LIMIT 5; 

```


cte
3 table
filterd_t1


window function



multiprocess
