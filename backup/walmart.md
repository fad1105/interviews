
You are building a backend service for an e-commerce platform like Amazon or Shopify that processes a stream of order events. Due to retries, payment gateway issues, or upstream inconsistencies: • Duplicate events for the same orderId may arrive • Events may arrive out of order • Later events may contain updated information (e.g., order status changes) Your task is to ensure that only the latest version of each order is retained while preserving certain ordering constraints.

```
[

  ("A", 100, "created"),

  ("B", 105, "created"),

  ("A", 110, "paid"),

  ("A", 108, "updated_address"),

  ("B", 120, "shipped"),

  ("C", 115, "created")

]
```

    ("A", 110, "paid"),
     ("B", 120, "shipped"),
       ("C", 115, "created")

unorderd_map< string, value > 

"A" --> full object 
"B" --> B






```cpp

```


You are given an array of CPU tasks, and a number n. Each CPU interval can be idle or allow the completion of one task. Tasks can be completed in any order, but there's a constraint: there has to be a gap of at least n intervals between two tasks with the same label. Return the minimum number of CPU intervals required to complete all tasks.


tasks
n 


```
A A A B B B C C C D D D
n = 2 

frequency
a --> 3 
b --> 2

(max_frequency -1) * (n+1) + total_max_freqeuncy_task   

2 * 3 + 1 
(3 - 1 ) * (2+1) + 4 

2*3 + 4 = 10 
12 

max(total_task,answer)

a --> 0
b --> 0  


A -- -- A -- -- A = 7 

A B -- A B -- A = 7 

a b c d a b c d a b c d 

12
```

```cpp
unordered_map<string,int> frequency ; 

for ( moment)
```

old soultion 

```
frequecy_map

time_map // time where i can run jth tasks

min_heap({time,task})

A A A B B 
{0,A}, {0,B}
{3,A}, { 0,B}
```


```cpp
#include <bits/stdc++.h>
using namespace std;


vector<tuple<string,int,string>> latestOrder(vector<tuple<string,int,string>>& events){
    
    unordered_map<string,tuple<string,int,string>> latest;
    
    for(auto &event: events) { 
        // check exist
        auto& [id,timestamp,status] = event ; 
        // else update
        if (!latest.count(id)) { 
            latest[id] = event;
        }
        else {
            auto& existingEvent = latest[id];
            if (get<1>(existingEvent) < timestamp) 
                latest[id] = event ; 
        }
        
    }
    
    //convert to list
    vector<tuple<string,int,string>> answer ; 
    
    for (auto& event: latest) { 
        answer.push_back(event.second);
    }
    return answer ; 
    
}

int main() {

    vector<tuple<string,int,string>> events = {
        {"A",100,"created"},
        {"A",110,"paid"},
        {"C", 115, "created"},
        {"B",105,"created"},
        {"A", 108, "updated_address"}
    };
    
    vector<tuple<string,int,string>> answer = latestOrder(events) ; 
    
    for(auto& event: answer){
        cout << get<0>(event)<< " " << get<1>(event) << endl ; 
    }
    return 0 ; 
    
}

```


