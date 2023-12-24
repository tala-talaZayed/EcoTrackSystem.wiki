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
* **Successful Response:** 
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
* **failed response: **
```ruby
{ 
    "success": 0, 
    "message": "Database connection error!" 
} 
or duplicate id or email
{ 
    "success": 0, 
    "message": "Duplicate email or user id!" 

} 
```

