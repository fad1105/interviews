

```cpp
template<typename T>
static bool compare(const T &a,const T &b){
    return a.second<b.second;
}
```

```cpp
// call with type 
compare<pair<vector<int>,int>>
```

https://stackoverflow.com/questions/31354120/finding-the-upper-bound-of-vector-of-pairs-based-on-second-value-of-pair