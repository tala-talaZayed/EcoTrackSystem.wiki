# Add Sample
* **URL:** `POST` http://localhost:3000/API/samples
* **Description:** This is responsible for creating a sample. It interacts with a database to get threshold corresponded to userid and dataid from user_data table and compare it with value in request body if the value greather than threshold value then the notification field will be added to the response body.
* **Request Example:**
```ruby
{
   "SampleId":70000 ,
   "DataId":1000 ,
   "UserId":1 ,
   "Value":7, 
   "Soruce":"Sensor"
}
```
* **Successfull Responses:**
```ruby
{ 
    "success": 1, 
    "data": { 
        "fieldCount": 0, 
        "affectedRows": 1, 
        "inserted": 0, 
        "serverStatus": 2, 
        "warningCount": 2, 
        "message": "", 
        "protocol41": true, 
        "changedRows": 0 
    } ,
    "message": "added successfully! "
}
```
```ruby
{ 
    "success": 1, 
    "data": { 
        "fieldCount": 0, 
        "affectedRows": 1, 
        "inserted": 0, 
        "serverStatus": 2, 
        "warningCount": 2, 
        "message": "", 
        "protocol41": true, 
        "changedRows": 0 
    } ,
    "message": "added successfully! ",
    "Notification" :"The threshold exceeded !"
}
```
**Failed Response Example:** 
```ruby
{
   "success" : 0 ,
   "message" : "Duplicate SampleId ! "
}
```
```ruby
{
   "success" : 0 ,
   "message" : "The threshold not found due to userId and dataid ! "
}
```
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 1,
    "message": "You are logged out! Please login."
}
```
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
