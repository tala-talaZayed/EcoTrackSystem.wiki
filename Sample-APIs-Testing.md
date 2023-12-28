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
   "message" : "Duplicate SampleId !"
}
```
```ruby
{
   "success" : 0 ,
   "message" : "The threshold not found due to userId and dataid !"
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

# Delete Sample

Request: DELETE http://localhost:3000/API/samples/:sampleId
Description: Deletes an environmental sample by its ID.
Test Cases
1.Successful Sample Deletion:

Request: DELETE http://localhost:3000/API/samples/70001
Expected Response:

`
{
    "success": 0,
    "message": "Database connection error!"
}
`


2.Attempt to Delete Non-Existing Sample:

Request: DELETE http://localhost:3000/API/samples/99999
Expected Response:

`{
    "success": 0,
    "message": "Database connection error!"
}`


# Get Samples by Data ID

Request: GET http://localhost:3000/API/samples/data/:dataId
Description: Retrieves environmental samples based on Data ID.
Test Cases
Retrieve Samples for Existing Data ID:

Request: GET http://localhost:3000/API/samples/data/1001
Expected Response:

```ruby
{
    "success": 1,
    "data": [
        {
            "sampleId": 70001,
            "dataId": 1001,
            "userId": 2,
            "source": "Sensor",
            "value": 8
        }
    ]
}
```

Attempt to Retrieve Samples for Non-Existing Data ID:

Request: GET http://localhost:3000/API/samples/data/9999
Expected Response:

```ruby
{
    "success": 0,
    "message": "Database connection error!"
}
```

# Get Samples by User ID

Request: GET http://localhost:3000/API/samples/user/:userId
Description: Retrieves environmental samples based on User ID.
Test Cases
Retrieve Samples for Existing User ID:

Request: GET http://localhost:3000/API/samples/user/2
Expected Response:

```ruby
{
    "success": 1,
    "data": [
        {
            "sampleId": 70001,
            "dataId": 1001,
            "userId": 2,
            "source": "Sensor",
            "value": 8
        }
    ]
}
```

Attempt to Retrieve Samples for Non-Existing User ID:

Request: GET http://localhost:3000/API/samples/user/9999
Expected Response:

```ruby
{
    "success": 0,
    "message": "Database connection error!"
}
```

# Get Samples by Source

Request: GET http://localhost:3000/API/samples/source/:source
Description: Retrieves environmental samples based on the source.
Test Cases
Retrieve Samples for Existing Source:

Request: GET http://localhost:3000/API/samples/source/Sensor
Expected Response:

```ruby
{
    "success": 1,
    "data": [
        {
            "sampleId": 70001,
            "dataId": 1001,
            "userId": 2,
            "source": "Sensor",
            "value": 8
        },
        {
            "sampleId": 70002,
            "dataId": 1002,
            "userId": 3,
            "source": "Sensor",
            "value": 12
        }
    ]
}
```

Attempt to Retrieve Samples for Non-Existing Source:

Request: GET http://localhost:3000/API/samples/source/Unknown
Expected Response:

```ruby
{
    "success": 0,
    "message": "Database connection error!"
}
```

# Get All Samples for Researcher
Request: GET http://localhost:3000/API/samples/all/researcher
Description: Retrieves all environmental samples for a researcher.
Test Cases
Retrieve All Samples for Researcher:

Request: GET http://localhost:3000/API/samples/all/researcher
Expected Response:

```ruby
{
    "success": 1,
    "data": [
        {
            "sampleId": 70001,
            "dataId": 1001,
            "userId": 2,
            "source": "Sensor",
            "value": 8
        },
        {
            "sampleId": 70002,
            "dataId": 1002,
            "userId": 3,
            "source": "Sensor",
            "value": 12
        }
    ]
}
```
Attempt to Retrieve All Samples for Non-Existing Researcher:

Request: GET http://localhost:3000/API/samples/all/unknown
Expected Response:

```ruby
{
    "success": 0,
    "message": "Database connection error!"
}
```

#Conclusion
The Sample API testing has covered various scenarios, including sample addition, deletion, and retrieval based on different criteria. By executing these tests, we ensure the proper functioning and reliability of the Sample API in the EcoTrackSystem project.