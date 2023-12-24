# User Regestration
* **URL:** `POST ` http://localhost:3000/API/users/
* **Description:** This is responsible for creating a user by hashing the provided password using bcrypt. It interacts with a database to store user 
information and handles duplicate entry errors gracefully. 
* **Request Body Example**:
   {
  "name": "Updated Employer Name",
  "email": "updated-email@example.com"
}     