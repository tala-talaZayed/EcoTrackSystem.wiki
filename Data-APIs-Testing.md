# Get All Data 
* **URL:** `GET ` http://localhost:3000/EcoSystem/data/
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
# Get Data By Group Name
* **URL:** `GET ` http://localhost:3000/EcoSystem/data/Group/groupnameExmple
* **Description:** This is responsible for retrieving all the data under a specific data group. The user will send the Data Group he wants in the request URL and will get a response with all the data types belonging to that group.
* **Successful Response Example:** 
```ruby
{
    {
    "success": 1,
    "data": [
        {
            "DataId": 1005,
            "DataName": "Temperature",
            "DataGroup": "Temperature ",
            "SensorName": "Temperature sensor"
        }
    ]
}
}
```
* **Failed Response Examples:**
    * Invalid Token in bearer token box in Postman
    * Wrong Data group name
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "There are no such Data Group with this name in the system !"
}
```
# Get Data by Data Name
* **URL:** `GET  ` http://localhost:3000/EcoSystem/data/Name/datanameExample
* **Description:** This is responsible for retrieving the information about the provided data name. The information contains the data id, group name and Sensor name can be used to collect samples for this data. The user must send the Data name he wants to get information about in the request URL. 
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "data": [
        {
            "DataId": 1004,
            "DataGroup": "Water Quality",
            "SensorName": "Water PH Sensor"
        }
    ]
}
```
* **Failed Response Examples:**
    * Invalid Token in bearer token box in Postman
    * Wrong Data name
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "There is no such Data with this name in the system !"
}
```
# Get Data by Data Id
* **URL:** `GET  ` http://localhost:3000/EcoSystem/data/idExample
* **Description:** This is responsible for retrieving the information about the provided data ID. The information contains the data name, group name, and Sensor name can be used to collect samples for this data. The user must send the Data Id he wants to get information about in the request URL. 
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "data": [
        {
            "DataName": "Soil Nutrient levels ",
            "DataGroup": "Soil Quality",
            "SensorName": "Soil Nutrient levels  Sensor"
        }
    ]
}
```
* **Failed Response Examples:**
    * Invalid Token in bearer token box in Postman
    * Wrong Data ID
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "There is no such Data with this ID in the system !"
}
```
# Get Data by Sensor Id
* **URL:** `GET ` http://localhost:3000/EcoSystem/data/Sensor/sensorIdExample
* **Description:** This is responsible for retrieving all the data that can use this sensor to collect sample data. The information for each data contains the data id, name, and group name. In addition to the provided Sensor name. The user must send the SensorId he wants in the request URL. 
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "data": [
        {
            "SensorName": "Light  intensity Sensor",
            "DataId": 1003,
            "DataName": "Light  intensity",
            "DataGroup": "Light  Quality"
        }
    ]
}
```
* **Failed Response Example:**
    * Invalid Token in bearer token box in Postman
    * Wrong Sensor ID
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "There is no such Data with this ID in the system !"
}
```
# Add New Data
* **URL:** `POST ` http://localhost:3000/EcoSystem/data/
* **Description:** This is responsible for adding new data type to the system. The admins have the authorization to do this. In the request body the admin provides the information about the new data type.
* **Request Body Example**:
```ruby
{
    "DataGroup":"Wind Information",
    "DataName":"wind direction",
    "SensorId":1
}
```
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "data": {
        "fieldCount": 0,
        "affectedRows": 1,
        "insertId": 1013,
        "serverStatus": 2,
        "warningCount": 0,
        "message": "",
        "protocol41": true,
        "changedRows": 0
    }
}
```
* **Failed Response Example:**
    * Invalid Token in bearer token box in Postman
    * Database connection error
    * Authorization problem.
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "database connection error !"
}
```
```ruby
{
    "success": 0,
    "message": "Unauthorized. Only admins can access this resource."
}
```
# Update Data By its Name
* **URL:** `PATCH ` http://localhost:3000/EcoSystem/data/Name/datanameExample
* **Description:** This is responsible for updating data information. The admins have the authorization to do this. In the request URL the admin must send the data name he wants to update, and in the request body he provides the new information.
* **Request Body Example**:
```ruby
{
    "DataName":"newDataname",
    "DataGroup": "newDataGroup",
    "SensorId" : 2
}
```
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "message": "updated!"
}
```
* **Failed Response Example:**
    * Invalid Token in bearer token box in Postman
    * Authorization problem
    * Wrong Data Name
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "Unauthorized. Only admins can access this resource."
}
```
```ruby
{
    "success": 0,
    "message": "not found"
}
```
# Update Data By its Id
* **URL:** `PATCH ` http://localhost:3000/EcoSystem/data/dataIdExample
* **Description:** This is responsible for updating data information. The admins have the authorization to do this. In the request URL the admin must send the data Id he wants to update, and in the request body he provides the new information.
* **Request Body Example**:
```ruby
{
    "DataName":"newDataname",
    "DataGroup": "newDataGroup",
    "SensorId" : 2
}
```
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "message": "updated!"
}
```
* **Failed Response Example:**
    * Invalid Token in bearer token box in Postman
    * Authorization problem
    * Wrong Data Name
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "Unauthorized. Only admins can access this resource."
}
```
```ruby
{
    "success": 0,
    "message": "not found"
}
```
# Delete Data By Id
* **URL:** `DELETE ` http://localhost:3000/EcoSystem/data/dataIdExample
* **Description:** This is responsible for deleting a data type from the system. The admins have the authorization to do this so in the request URL the admin must send the data Id he wants to delete.
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "message": "deleted!"
}
```
* **Failed Response Example:**
    * Invalid Token in bearer token box in Postman
    * Authorization problem
    * Wrong Data Id
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "Unauthorized. Only admins can access this resource."
}
```
```ruby
{
    "success": 0,
    "message": "not found"
}
```
# Delete Data By its Name
* **URL:** `DELETE ` http://localhost:3000/EcoSystem/data/Name/datanameExample
* **Description:** This is responsible for deleting a data type from the system. The admins have the authorization to do this so in the request URL the admin must send the data id he wants to delete.
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "message": "deleted!"
}
```
* **Failed Response Example:**
    * Invalid Token in bearer token box in Postman
    * Authorization problem
    * Wrong Data Id
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "Unauthorized. Only admins can access this resource."
}
```
```ruby
{
    "success": 0,
    "message": "not found"
}
```
# Delete Data By Group Name
* **URL:** `DELETE ` http://localhost:3000/EcoSystem/data/Group/dataGroupExample
* **Description:** This is responsible for deleting a data group and all its sub types from the system. The admins have the authorization to do this so in the request URL the admin must send the data group name he wants to delete.
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "message": "deleted!"
}
```
* **Failed Response Example:**
    * Invalid Token in bearer token box in Postman
    * Authorization problem
    * Wrong Data Id
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "Unauthorized. Only admins can access this resource."
}
```
```ruby
{
    "success": 0,
    "message": "not found"
}
```