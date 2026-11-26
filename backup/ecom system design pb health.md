

Customer is placing order for multiple products and reserve inventory and make payment like flipkart/amazon


FUncational requirement: 
Seach product
Placing the order 
Making payment


Add Multliplue product cart 
Checkout cart 
Create the order 
Perform Payment 
Reserver the inventory for order 
Prevent the overselling 


Nono function
Scalable 
Available 
Consistency 
Durability 
Concourrecy
Indempotory ( order , payment, receiving the order ) 




customer 
Id 
Email 
name

Product 
Id 
Name 
Catogory_id 

SKU 
Id
Product_id
Price 
currency


Order 
Id 
Customer_id 
Status 
Amount
Idempotant_key




Payment
Id 
Order_id
Amount
Status
gatway_pyament_id


Order item
sku_Id
Order_id 
Quentlty 
Unit_price
status


Invetory_reservation 
sku_Id
Order_id: FK(order)
Quentity : int 
Status: varchar


Inventory
sku_id
Total_quentity
Avaliable_quentyr
Reserved qeuntiry 
Sold quantity 


Refund 
Order_id 
Gatway_payment_id
Amount

Oreder_item_calaation 
Id 
Order_item_id
Quentiry
Status
Refund amount
refeund_id



Strategy 
Payment
Pricing 


Factory 
Payment provider
Sms provide 


State pattern Order , payment


Facade pattern : 



Customer1 : iphone , ipad







post_id
