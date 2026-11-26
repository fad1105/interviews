```python
a = [1, 2]
b = [1, 2]

print(a == b)
print(a is b)
```



text = "python is good and python is fast"

word freq

```python
def get_freq(s): 
  freq = {}
  str_list =  s.split(" ")
  for st in str_list: 
    freq[st] = freq.get(st,0) +1
  return freq

print(get_freq("python is good and python is fast"))
```