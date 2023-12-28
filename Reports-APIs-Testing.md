# Add New Report
* **URL:** `POST ` http://localhost:3000/EcoSystem/report/
* **Description:** The currently logged-in user can send the request to submit a report about an environmental issue. The request body holds the report Information such as the report Title, Description, and the issue Location.
* **Request Body Example**:
```ruby
{
    "Title":"pollution1",
    "Description":"A larg amount of waste",
    "Location": "kiuodm"
}
```
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "data": {
        "fieldCount": 0,
        "affectedRows": 1,
        "insertId": 8,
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
    * Error Insertion to Database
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
    "message": "An error occurred! This Report has not been submitted!"
}
```
```ruby
{
    "success": 0,
    "message": "You are logged out !"
}
```
# Update Report
* **URL:** `PATCH ` http://localhost:3000/EcoSystem/report/reporttitlExample
* **Description:** The currently logged-in user by sending this request can update his already submitted report. The user sends in the request URL the report title to be modified and in the request body, he sends the new information.
* **Request Body Example**:
```ruby
{
    "Title":"pollution",
    "Description":"A larg amount of waste",
    "Location": "kiuodm"
}
```
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "message": "Updated Successfully!"
}
```
* **Failed Response Example:**
    * Invalid Token in bearer token box in Postman
    * No submitted report by this user with this title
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
    "message": "Can't find a report with this title submitted by you!"
}
```
```ruby
{
    "success": 0,
    "message": "You are logged out !"
}
```
# Delete Report
* **URL:** `DELETE ` http://localhost:3000/EcoSystem/report/reporttitlExample
* **Description:** The currently logged-in user by sending this request can delete his already submitted report. The user sends in the request URL the report title he wants to delete.
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "message": "Deleted Successfully!"
}
```
* **Failed Response Example:**
    * Invalid Token in bearer token box in Postman
    * No submitted report by this user with this title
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
    "message": "There is no report with this Titel!"
}
```
```ruby
{
    "success": 0,
    "message": "You are logged out !"
}
```
# Get All Reports
* **URL:** `GET ` http://localhost:3000/EcoSystem/report/
* **Description:** This is responsible for retrieving all the reports submitted by different users. Only the Admin have the authorization to access all these Reports.
* **Successful Response Example:** 
```ruby
{
    "success": 1,
    "data": [
        {
            "id": 6,
            "Title": "pollution",
            "Description": "A larg amount of waste",
            "Location": "kiuodm",
            "UserId": 10
        },
        {
            "id": 7,
            "Title": "pollution2",
            "Description": "A larg amount of waste1",
            "Location": "london",
            "UserId": 10
        }
}
```
* **Failed Response Examples:**
    * Invalid Token in bearer token box in Postman
    * Authorization problem
    * NO Submitted Reports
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
    "message": "Unauthorized. Only admins can access this resource."
}
```
```ruby
{
    "success": 0,
    "message": "There is Reports submitted to review!"
}
```
```ruby
{
    "success": 0,
    "message": "You are logged out !"
}
```
