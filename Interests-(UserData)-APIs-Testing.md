# Get The Current User Intrest
* **URL:** `GET ` http://localhost:3000/EcoSystem/User/Intrests/
* **Description:** When the logged-in user sends this request he will get a list of the data he is interested in. For each data Interest he will get the data id, name, group name, and the Threshold value he has selected. 
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "data": [
        {
            "DataId": 1000,
            "DataName": "Air carbon dioxide level",
            "DataGroup": "Air Quality",
            "Threshold": 50
        },
        {
            "DataId": 1001,
            "DataName": "Air pressure",
            "DataGroup": "Air Quality",
            "Threshold": 50
        }
}
```
* **Failed Response Examples:**
    * Invalid Token in bearer token box in Postman
    * The user doesn't Have any Interests
    * logged out user 
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "You haven't select any data interests yet!"
}
```
```ruby
{
    "success": 0,
    "message": "You are logged out !"
}
```
# Get Specific Data Threshold for Current User
* **URL:** `GET ` http://localhost:3000/EcoSystem/User/Intrests/Threshold/1000
* **Description:** This is responsible for retrieving the Threshold value for specific data interest for the currently logged-in user. The user sends the data Id in the request URL, and then he will get the Threshold value.
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "data": [
        {
            "Threshold": 50
        }
}
```
* **Failed Response Examples:**
    * Invalid Token in bearer token box in Postman
    * The user has NO Interest in the Data provided
    * logged out user 
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "Can't find this data interests!"
}
```
```ruby
{
    "success": 0,
    "message": "You are logged out !"
}
```
# Add New Data
* **URL:** `POST ` http://localhost:3000/EcoSystem/User/Intrests/
* **Description:** This is responsible for adding new data Interest for the currently logged-in user. The user sends in the request body the data id he wants to add to its interests and the Threshold value he wants. 
* **Request Body Example**:
```ruby
{
    "dataId":1000,
    "threshold":50
}
```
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
    * Connection error
    * logged out user 
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
```ruby
{
    "success": 0,
    "message": "An error occurred! This Interest has not been inserted!"
}
```
```ruby
{
    "success": 0,
    "message": "You are logged out !"
}
```
