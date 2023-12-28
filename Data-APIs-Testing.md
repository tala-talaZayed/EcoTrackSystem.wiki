# Print All Data 
* **URL:** `POST ` http://localhost:3000/EcoSystem/data/
* **Description:** This is responsible for retrieving all the data types in the system, their id, name, group name and the sensor Id can be used to collect samples for this data. 
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "data": [
        {
            "DataId": 1000,
            "DataGroup": "Air Quality",
            "DataName": "Air carbon dioxide level",
            "SensorId": 8
        },
        {
            "DataId": 1001,
            "DataGroup": "Air Quality",
            "DataName": "Air pressure",
            "SensorId": 4
        }
}
```
* **Failed Response Example:**
    * Invalid Token in bearer token box in Postman
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```


