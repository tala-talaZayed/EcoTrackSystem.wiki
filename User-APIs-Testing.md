# Create User
* **URL:** `POST ` http://localhost:3000/API/users/
* **Description:** This is responsible for creating a user by hashing the provided password using bcrypt. It interacts with a database to store user 
information and handles duplicate entry errors gracefully. 
* **Request Body Example**:
```ruby
{
    "UserId":1 ,
    "UserName": "username1",
    "Email": "username1@mail.com",
    "Password": "123456",
    "mobile": "059295293",
    "Location":"cityname",
    "Socre":"1" 
}
```
* **Successful Response Example:** 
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
    } 
}
```
* **Failed Response Examples:**
```ruby
{ 
    "success": 0, 
    "message": "Database connection error!" 
} 
{ 
    "success": 0, 
    "message": "Duplicate email or user id!" 

} 
```
# delete user (for current profile)
* **URL:** `delete` http://localhost:3000/API/users/
* **Description:** This is responsible for deleting the user account of the currently logged-in user. It checks for an active session and, if the user is logged in, interacts with a database to delete the user's account. The method returns a JSON response indicating the success or failure of the operation.
* **Successful Response Example:**
```ruby
{ 
    "success": 1, 
    "message": "deleted!" 
} 
```
* **failed Response Examples:**
     * Duplicate delete request  
```ruby
{
    "success": 0, 
    "message": "not found" 
} 
```
     * Delete request for logged out user 
```ruby
{ 
    "success": 0, 
    "message": "You are logged out! Please login." 
} 
```
