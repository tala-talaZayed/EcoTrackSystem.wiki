# Overview
The EcoTrackSystem API has been meticulously crafted to offer a robust collection of endpoints tailored for managing data associated with users, environmental data, reports, and sensor information. Functioning as the backbone for the EcoTrackSystem project, this API streamlines communication between clients and the server.

This project is centered around creating a web application dedicated to environmental tracking and reporting. It establishes a framework for users to interact with the system by submitting environmental reports, managing their interests, and handling sensor-related information. Administrators have the ability to oversee the system's functionality, ensuring efficient environmental data management.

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
`Authentication folder:` Contains autherization method to generate a token for each loggedin user and check if the bearer token in postman is equal to it or no.

`DB folder:` establishes a MySQL database connection pool for the ecotracksystem database on localhost utilizing the createPool function from the "mysql" library.

`users folder:` Contains API endpoints for managing users. It includes creating new user, updating current logged in user, deleting current logged in use, login, logout, getting users by similar location for current logged in user. The endpoints are implemented in the `user.controler.js` file and the queries in `user.service.js` file and the routers in `user.router.js`

* The external Weather API using the getUserWeather function in user.controller.js. Axios handles asynchronous calls by appending the city parameter to the API endpoint. The retrieved weather data, obtained with a secure API key, enhances user insights

`data folder:` Contains API endpoints for managing the Data Types supported in this system. It includes features such as adding new data, updating, and deleting existing ones. Admin authorization is required for these actions, while other features for retrieving data do not need specific authorization.

`sample folder:` Manages API endpoints related to environmental samples within the EcoTrackSystem. This module allows users to perform various operations on samples, including creating new samples, deleting existing samples by ID, and retrieving samples based on different parameters like DataID, UserID, and source. Additionally, the system compares sample values with predefined thresholds, and if exceeded, a notification is added to the response. The successful responses include details about the affected rows and server status. In case of errors, the system handles scenarios like duplicate SampleID, missing threshold data, invalid tokens, or logged-out users, providing appropriate error messages for each situation. This structure ensures efficient sample management while maintaining security and integrity in the EcoTrackSystem.

`Report folder:` Contains API endpoints for reporting environmental issues. It includes features that enables the user to submit a new report, modify an already submitted one, or even delete it. The Admin only can review the submitted ones.

`userData folder:` Contains API endpoints for handling the Interest relationship between the user and the data. It includes features that enable the user to retrieve his interest, add new data to his interest, and update or delete an existing one.

`Sensor folder:` Contains API endpoints for managing the Sensor introduced by the system which can be used for collecting the sample data. it includes features that enable the user to retrieve the sensors in the system. In addition, other features that require Admin authorization, like adding a new sensor and updating or deleting an existing one.
 


# API Documentation
* Install Postman on your local machine if you haven't already.
* Import the Postman collection file provided in the repository.
* You will find a list of API endpoints with their respective documentation, including request formats and response structures.
# Database
The API utilizes the database schema outlined in ecotracksystem.sql in the database folder, which defines the following models:
* User
* EcoData
* Sample
* Sensor
* Reports

The relationships between these models are as follows:
* Many users can be interested in many data.
* Each User can submit one or many reports. 
* One Sensor can be used to collect samples for many data types.
* Each Sample data must belong to one Data type.
* Each Sample data must be inserted by one user.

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
* Download all the IDEs you need: the visual code (VScode), MySQL Server, MySQL WorkBench and Postman.
* Clone the [EcoTrackSystem project in your VScode IDE.
* In the app.js update the port number on which your Express.js application will listen for incoming HTTP requests, or you can use the 3000 we used.
```ruby
app.listen(3000, ()=>{
    console.log("hello");
}
```
* Download and Import ecotracksystem.sql database file provided in the database folder in your MySQL WorkBench.
* Update the database connection information in the database.js file located in the DB folder to goes with your information, such as your host, user, password, etc.
```ruby
const pool = createPool({
  host: "localhost",
  user:"root",
  password : "", 
  database : "ecotracksystem",
  connectionLimit:10,
  port : 3306
});
```
* Install the required libraries by typing this command in your terminal:

``` npm i ``` : This command is used to install all the dependencies listed in the package.json file. It downloads and installs the required packages from the npm registry into the node_modules directory.
* Run the project by typing node app.js in your terminal.

# Documentation and Testing
The API documentation is created with Postman, offering thorough explanations of each endpoint, including expected inputs and response formats. Postman also facilitates seamless testing of API functionality, empowering developers to verify and troubleshoot their API requests and responses.

To run the tests:

* Set up the project, ensuring all dependencies are installed.
* Execute the testing command as outlined in the project's documentation.
The tests will run, and the results will be presented, indicating the success or failure of each test case.
You can also use the Postman collections we provided in the Postman folder for the testing process.
# Conclusion
In conclusion, the EcoTrackSystem API offers a resilient array of endpoints, efficiently handling user, environmental data, reports, and sensor-related information. Adhering to RESTful design principles, incorporating security measures, and harnessing contemporary technologies, the API stands as a dependable and scalable solution for the development of an effective environmental tracking and reporting system
