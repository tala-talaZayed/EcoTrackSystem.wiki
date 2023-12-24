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

