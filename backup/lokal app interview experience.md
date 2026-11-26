
# Round 3 

```
Design a website similar to https://www.eenadu.net/


Features : 
Build nev bar which have multiple category
Latest news
Useful topics 
Recommendation for the same topic which opened

Non functional
Highly available 
Low latency 
Secure

Database : 
We 

ACID



Category will not have subcategory


POST /news

Category : multiple category
News contant : image/video (s3) -> link 
Topic : 


GET presign-url 
GET topices
POST topic


News
Id : UUID
Content : varacar
videoUrl : string
thumbneelUrl : string 
Views : int
Posted_at : Date



Topic 
Id : id


Image
Id
Url : string
newsId : UUID

Catagory: 
Id :  int
Name : string


NewsHasCatagery : 
Id : int
Category : int
newsId : UUID

NewsHasTopic:
Id : int
News_id : UUID
Topic_id : int 

Top 5 new in a category 


Top 5 topics in a category (category id 1) based on 3 days of news pieces.

Get topics


Select topic_id 
f


(Select 
	News_id
From 
	NewsHasCatagery AS NC , news as n 
Having 
	Date gt 3RDDate
)

Find a same category news 





```



backend 
presigned url
bucket.aws.com/based