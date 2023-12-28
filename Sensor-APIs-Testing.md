# Get All Sensors 
* **URL:** `GET ` http://localhost:3000/EcoSystem/sensor/
* **Description:** This is responsible for retrieving all the sensors in the system, for each sensor it returns its id and name.
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "data": [
        {
            "SensorId": 1,
            "SensorName": "Wind Sensor"
        },
        {
            "SensorId": 2,
            "SensorName": "Light  intensity Sensor"
        },
        {
            "SensorId": 3,
            "SensorName": "Water PH Sensor"
        }
}
```
* **Failed Response Example:**
    * Invalid Token in bearer token box in Postman
    * Error retrieving the data from the database
    * No Sensors in the system
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": 'Error while getting the sensors'
}
```
```ruby
{
    "success": 0,
    "message": "There is no sensors in the system !"
}
```
# Create Sensor
* **URL:** `POST ` http://localhost:3000/EcoSystem/sensor/
* **Description:** This is responsible for adding new sensor to the system. The admins have the authorization to do this. In the request body the admin provides the information about the new sensor.
* **Request Body Example**:
```ruby
{
    "SensorName":"NewSensor"
}
```
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "data": {
        "fieldCount": 0,
        "affectedRows": 1,
        "insertId": 13,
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
    * Database Insertion error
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
    "message": 'Error adding the sensor'
}
```
```ruby
{
    "success": 0,
    "message": "Unauthorized. Only admins can access this resource."
}
```
# Update Sensor
* **URL:** `PATCH ` http://localhost:3000/EcoSystem/sensor/sensorIdExample
* **Description:** This is responsible for updating Sensor information. The admins have the authorization to do this. In the request URL the admin must send the sensor Id he wants to update, and in the request body, he provides the new information.
* **Request Body Example**:
```ruby
{
    "SensorName":"NewSensor1"
}
```
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "message": 'Error updating sensor'
}
```
* **Failed Response Example:**
    * Invalid Token in bearer token box in Postman
    * Authorization problem
    * Error in Database 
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
    "message": 'Error updating sensor'
}
```
# Delete Data By Id
* **URL:** `DELETE ` http://localhost:3000/EcoSystem/sensor/sensorIdExample
* **Description:** This is responsible for deleting a sensor from the system. The admins have the authorization to do this so in the request URL the admin must send the sensor ID he wants to delete.
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "data": {
        "fieldCount": 0,
        "affectedRows": 1,
        "insertId": 0,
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
    * Authorization problem
    * Error in Database 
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
    "message": 'Error deleting sensor'
}
```