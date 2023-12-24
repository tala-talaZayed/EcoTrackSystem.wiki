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
    * Database connection error
    * Duplicate email or user id
    * Invalid Token in bearer token box in postman
```ruby
{ 
    "success": 0, 
    "message": "Database connection error!" 
} 
```
```ruby

{ 
    "success": 0, 
    "message": "Duplicate email or user id!" 

} 
```
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
# login 
* **URL:** `POST` http://localhost:3000/API/users/login
* **Description:** This method handles user login by verifying the provided email and password against the stored credentials in the database. If the login is successful, it generates a JSON Web Token (JWT) for authentication and sets an active session flag for the current user. 
* **Request Example:** 
```ruby
{
    "Email": "userExample@mail.com",
    "Password": "123456"
}
```
* **Successful Response Example:**
```ruby
{
    "success": 1,
    "message": "login done successfully!",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyZXN1bHQiOnsiV.................."
}
```
* **Failed Response Examples**
    * Invalid email or password
```ruby
{
    "success": 0,
    "data": "Invalid email or password!"
}
```

# delete user (for current user)
* **URL:** `DELETE` http://localhost:3000/API/users/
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
     * Delete request for logged out user 
     * Invalid Token in bearer token box in postman
```ruby
{
    "success": 0, 
    "message": "not found" 
} 
```
```ruby
{ 
    "success": 0, 
    "message": "You are logged out! Please login." 
} 
```
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
# Update user (for current user)
* **URL:** `PATCH` http://localhost:3000/API/users/
* **Description:** This method is responsible for updating the information of the currently logged-in user. It checks for an active session and, if the user is logged in, interacts with a database to update the user's information, including the hashed password. The method returns a JSON response indicating the success or failure of the update operation. 
* **Request Example:**
```ruby
{
    "UserName": "newUserName",
    "Email": "NEW@mail.com",
    "Password": "new",
    "mobile": "new" ,
    "Location":"new",
    "Socre":"0"
}
```
* **Successful Response Example:** 
```ruby
{  
    "success": 1, 
    "message": "updated!" 
} 
```
* **Failed Response Examples:**
    * update request for logged out user 
    * Invalid Token in bearer token box in postman
```ruby
{ 
    "success": 0, 
    "message": "You are logged out! Please login." 
} 
```
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
# Get users by username
* **URL:** `GET` http://localhost:3000/API/users/userexample1
* **Description:** This retrieves users by same username in URL (userexample1) . It checks for an active session, and if the user is logged in, it interacts with a database to fetch users based on the provided username. The method returns the user information in a JSON format, excluding the password.
* **Successful Response Example:**
```ruby
{
    "success": 1,
    "data": [
        {
            "Email": "userexample1@mail.com",
            "mobile": "0593277823",
            "Location": "Morraco"
            "Socre": 1
        },
        {
            "Email": "userexample2@mail.com",
            "mobile": "0593277823",
            "Location": "Gaza"
            "Socre": 1
        }
    ]
}
```
* **Failed Response Examples:**
     * Request by logged out user 
     * no users found 
     * Invalid Token in bearer token box in postman
```ruby
{
    "success": 1,
    "message": "You are logged out! Please login."
}
```
```ruby
{
    "success": 0, 
    "message": "There are no users with this UserName!" 
} 
```
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
# Get users with similar location
* **URL:** `GET` http://localhost:3000/API/users/Location/LocationExample1
* **Description:** This retrieves users with a similar location to the location in URL (LocationExample1). It interacts with a database to fetch users based on the provided location. The method returns the user information in a JSON format, excluding the password.
* **Successfull Response Example:**
```ruby
{
    "success": 1,
    "data": [
        {
            "UserName": "user1",
            "Email": "user1@mail.com",
            "mobile": "0593277823",
            "Location": "LocationExample1",
            "Socre": 1
        },
        {
            "UserName": "user2",
            "Email": "user2@mail.com",
            "mobile": "0593277823",
            "Location": "LocationExample1",
            "Socre": 1
        }
    ]    
}
```
* **Failed Response Examples:**
     * Request by logged out user
     * No users with similar location
     * Invalid Token in bearer token box in postman
```ruby
{
    "success": 1,
    "message": "You are logged out! Please login."
}
```
```ruby
{
    "success": 0, 
    "message": "There are no users with similar Location!"
} 
```
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
# logout 
* **URL:** `POST` http://localhost:3000/API/users/logout
* **Description:** This method handles user logout by checking if a user is currently logged in based on their email. If a user is logged in, it updates the active session status to false; otherwise, it returns a message indicating that there is no user currently logged in.
* **Successfull Response Example:**
```ruby
{
    "success": 1,
    "message": "Logout successful"
}
```
* **Failed Response Example**
    * Invalid Token in bearer token box in postman
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```




