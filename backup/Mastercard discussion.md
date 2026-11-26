

```java
class Parent {  
    protected void display() {

                 System.out.println(“Parent Display”);

}  
}  
  
class Child extends Parent {  
    void display() {

                 System.out.println(“Child Display”);

}  
}
// Main 
Child c = new child();
c.display()
```



```java
class Parent {
    static void display() {
        System.out.println("Parent static");
    }
}
class Child extends Parent {
    static void display() {
        System.out.println("Child static");
    }
}
public class Test {
    public static void main(String[] args) {
        Parent p = new Child();
        p.display();
    }
}
```

complie 
output: Parent static

```java
class Parent {
    void show() throws Exception {
                 System.out.println(“Parent Display”);
}
}
class Child extends Parent {
    void show() {
		System.out.println(“Parent Display”);
	}
}

// main
Child c = new Child();
c.show(); 
```

output: Parent Display


```python
public static int mystery() {
    try {
        return 1;
    } finally {
        return 2;
    }
}
```


- facotry
- builder
- strgtry
- facade



notification 
email, sms, push


- card
- net backing
- upi payment


request 

if request.type = card 

if request.type = netbacking  

if reques.ttype = 

paymentProcessor pp = getPaymentprocess.getProcessor("type")

pp.process() ; 

interface paymentProcess{
	void process() ; 
} 

class cardPaymentProcessor implment paymentprocess { 
}


call getPaymentprocessor { 
	getProcessor()
		
}


singleton

spring boot 




```java

implmentation
class cardDetail()

cardreader

EPI ( service)
DB  ( )



not ready
EPI till i don't have DB 

EPI
DB


@speficer(@prorty())
cardReadService Card









```


rabbitmq/kafka


producer --> kafka <-- consumer ( message)

ack : 0 , 1 , all 

posion pill



postgreSQL vs cassdra


- Joins 
	- set theory


delete ( dml)
drop ( ddl)
trancate ( ddl)


rollback commit 


txn{

commit
}
rollback


drop/trancate ddl ( autocommited )



---

group by .... having ...



---

1. fenil@gmail.com
2. fenil@gmail.com ( this should be deleted)
id     : 
email : 
( duplicate email)

for 
		count first 
			> 1 
				delete 


delete  not in (id)
// duplicate email 
select min(id)
from employee_email
group by email having count(id) > 1


batch processing 
card payment

spring batch
