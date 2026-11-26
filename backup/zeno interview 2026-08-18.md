


collection of ojb 
- timestemp 
	- 10 or 11 AM

via API 

```
{
   payload[] = "adfafasfasdf",
   ts = 10
}
```

```
{10, 10, 11, 10, 10, 10, 11, 10, 10, 11}
```

output : function all 10's left 11 in right 


```cpp

#include <bits/stdc++.h>
using namespace std;


class Objects{
    public: 
	int timesteps;
	
	Objects(int _timesteps) { 
	    this->timesteps = _timesteps;
	}
	
};

void swapObjects(vector<Objects>& objList, int leftPtr,int rightPtr) { 
	Objects temp = objList[leftPtr] ; 
	objList[leftPtr] = objList[rightPtr] ; 
	objList[rightPtr] = temp ; 
}


void sortObjects(vector<Objects>& objList) { 
	int n = objList.size() ; 
	int leftPtr = 0 ; 
	int rightPtr = n -1 ; 
	while ( leftPtr < rightPtr) { 
		if(objList[leftPtr].timesteps == 11) { 
			// searh 10 on the right side 
			while ( leftPtr < rightPtr && objList[rightPtr].timesteps != 10) { 
				rightPtr--; 
			}
			// swap both objects 
			swapObjects(objList,leftPtr,rightPtr) ; 
			rightPtr--;
		}
		leftPtr++; 
		
	}
}



int main() {
	// your code goes here

    vector<Objects> objList ; 
    objList.push_back(Objects(10)) ; 
    objList.push_back( Objects(11)) ; 
    objList.push_back(Objects(11)) ; 
    objList.push_back(Objects(10)) ; 
    objList.push_back(Objects(11)) ; 
    
    sortObjects(objList) ; 
    
    int n = objList.size() ; 
    for ( int i =0 ;i < n ;i++) { 
        cout << objList[i].timesteps << " " ; 
    }
    cout << endl ; 
    return 0 ; 
    
    


}




```



300 - 500 IOT device 
10 different attribute 
every one minute frequency 

trafic dencity 
- number of vehicle pass per minute 

dashboard 
- density 
	- overall 


Functional requriment
- collect all matrix 
- 
- dashboard aggrigation
- device management
	- addition 
	- deletion
	- update

non functional requrment 
- highly avaliable 
- high writes
- 


collector 500 * 60 * 24 * 365 = 262MB ( node)



### API 

write api

/injest/{IOT_id}
POST
- number Of vehicle 
- timestep


timeserice database 





---

room 
- 1 entrance 
- long pasage 
- 1 enter and 1 exit 


senser : pass signal 
- api call 

- 

count # people 

room has empty







apeche flink, amazon kinsis 
- real time data 
- per min



--- 
query slow 

visiblity reduce 

calculation --> 5 min