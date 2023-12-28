# Overview
# Technologies Used
* MySQL: open-source relational database management system.
* Postman: API testing tool.
* VS code: A Source-code editor. 
* Libraries:
    * express: A fast, minimalist Node.js web framework (Express.js) simplifying the creation of web servers and APIs by providing tools for routing, 
      middleware, and HTTP request/response handling.
    * mysql: Node.js library facilitating interaction with MySQL databases, providing methods for managing database connections.
    * jsonwebtoken: library for generating and verifying JSON Web Tokens (JWT).
    * bcrypt: library for securely hashing passwords, utilizing one-way hashing functions.
# Using RESTAPI principle as architectural style
Our project is built on a RESTful API, aligning with the principles of Representational State Transfer (REST). This architectural pattern supports CRUD operations. It is based on the HTTP protocol, fundamental to global web communication, adds to its RESTful APIs utilize standard HTTP methods—GET, POST, PUT, DELETE—to execute diverse operations on resources. A notable advantage is the clear separation from frontend design. This separation facilitates independent work on backend and frontend components, allowing for efficient collaboration, regardless of the team's size. Moreover, the syntax integrates smoothly with Node.js, making it particularly convenient. The API returns responses in JSON format, which is easily managed and parsed within the Node.js environment.
# Project Structure
`**Authentication folder:**` Contains autherization method to generate a token for each loggedin user and check if the bearer token in postman is equal to it or no.

`DB folder:` establishes a MySQL database connection pool for the ecotracksystem database on localhost utilizing the createPool function from the "mysql" library.

`users folder:` Contains API endpoints for managing users. It includes creating new user, updating current logged in user, deleting current logged in use, login, logout, getting users by similar location for current logged in user. The endpoints are implemented in the `user.controler.js` file and the queries in `user.service.js` file and the routers in `user.router.js`

`data folder:` 

`sample folder:`

`Report folder:`

`Interests folder:`

# API Documentation
* Install Postman on your local machine if you haven't already.
* Import the Postman collection file provided in the repository.
* You will find a list of API endpoints with their respective documentation, including request formats and response structures.
# Database

# Security
**User Authentication:** All endpoints require login and then tokenValidation.js
 file will generate a token for each logged in user and check if the bearer token in postman is equal to it or no if the token invalid the response of any request is 
```ruby
{
    "success": 0,
    "message": "Invalid Token !!"
}
```
**User Authorization:** Access to certain API endpoints is restricted based on user roles and permissions, ensuring that only authorized users can perform sensitive operations.
Some APIs will check the ISAdmin column in the current logged-in user and if it is False then the access will be denied to that request. The response will be like this:
```ruby
{
    "success": 0,
    "message": "Unauthorized. Only admins can access this resource."
}
```

# How to run the project in your PC

# Documentation and Testing

# Conclusion

