---

## **Welcome to the RentItOut Wiki!**

---

## **Introduction**

Our main goal for this project was to create a robust and scalable backend for **RentItOut**, a platform where users can rent out everyday items they own but rarely use. We aimed to design a well-structured application that is both reliable and easy to extend, following organized design patterns and best practices.

**RentItOut** is built using a **layered architecture** that includes **Model-View-Controller (MVC)** as well as a dedicated **Service layer**. This layered approach allows us to clearly separate concerns and responsibilities within the application:
- **Controllers** manage incoming requests and direct them to the appropriate services.
- **Services** handle business logic, interacting with models and performing data manipulation independently of the controllers.
- **Models** define the data structure and represent the database schema.

This structure not only provides a clean and modular codebase but also enhances **reusability** and **maintainability** by encapsulating business logic within the service layer, making it easier to modify or extend features without impacting the entire application.

In addition, **RentItOut** relies on **RESTful APIs** to enable efficient communication between client and server, following standard web protocols to allow seamless integration with other systems.

---

## **File Structure**
Here’s an overview of the directory structure we used for RentItOut:

![image](https://github.com/user-attachments/assets/b65efbd4-b5bc-449b-b026-ea909e857bf2)

- The **config** folder contains essential configuration files that establish connections, manage database setup, and control environment settings. These configurations are crucial for the smooth functioning of the RentItOut platform, especially in ensuring reliable database interactions and flexible environment handling. Here’s an overview of each file:

     **database.js**
     This file is responsible for defining the MySQL database connection settings and establishing a connection to the database. We utilize mysql2 as our 
     database client and load environment variables using dotenv to keep sensitive information (e.g., database credentials) outside of the codebase.

     **migrate.js**
     This script handles database migrations. Migrations help automate the creation and modification of tables and other database objects. Running this 
     file will set up the required schema for the RentItOut project.

     **seed.js**
     The seed.js file populates the database with initial data, which is helpful for testing or setting up sample data. It includes predefined entries 
     for roles, users, categories, and items, among other entities, allowing you to quickly prepare a functioning database with realistic data.

     **dropTables.js**
     this drops all tables from the database, ensuring a clean slate. This is especially useful during development when you need to reset the 
     database structure without retaining previous data.
 
     **clearRecords.js**
     This script is responsible for clearing records from all tables without dropping the tables themselves. It’s useful for situations where you want to 
     retain the structure but remove all data, allowing for quick resets without affecting schema design.

- **models**
This folder contains data models representing different entities in our database. Each model is defined using basic SQL queries, directly interfacing with the MySQL database to perform operations like retrieval, creation, updating, and deletion .. etc. This approach provides control over database queries without the abstraction layer of an ORM.

- **controllers**  
Controllers are responsible for handling requests, processing data, and sending appropriate responses. Each controller corresponds to a specific model or feature in the application, managing the business logic and communication between the model and the view, ensuring that the application functions efficiently and effectively.

- **services**  
The services folder contains the business logic layer of the application. It acts as an intermediary between the controllers and the models, handling complex operations and ensuring that data is processed and manipulated correctly. Services help keep controllers lightweight by separating concerns, making the code more modular, reusable, and easier to maintain.

- **routes**
The routes folder defines HTTP endpoints and links each to a specific controller method. Routes provide the entry points for API calls, directing requests to the correct functionality based on the URL and HTTP method.

- **.gitignore**: specifies files and directories that Git should ignore, preventing them from being added to the repository for example: node_modules.

- **middleware**
This folder contains middleware function that are used to manage authentication For example: authMiddleware.js: Validates user tokens and permissions.

- **images**  
The images folder stores visual assets used throughout the application. This includes the logo for email communications and other images such as the project readme visuals, which help enhance the presentation and branding of the application in both the user interface and documentation.

- **utils**
Utility modules used across the application, including helper functions for date calculations, error handling, or data formatting foe example : 
sendEmail.js 
validators.js

- **.env**: Used to store sensitive information and configuration variables required by the application, such as database credentials, API keys, and other environment-specific settings. This file is excluded from version control for security.

- **api.js**: The main entry point of the application, where the Express server is set up, middleware is applied, and routes are initialized.

---
## **Outputs from System Email Notifications**
- **Rental Checkout Confirmation**: Sent when a rental transaction is confirmed, outlining the rental item(s), dates, prices per day, quantities, deposit, subtotal, logistics, payment method, user info, and bill details.

![EmailConfirm](https://github.com/user-attachments/assets/7e6626ca-bcac-4f2e-9ac6-4b30a44c3e88)
![EmailConfirmation](https://github.com/user-attachments/assets/68ac84d8-cac8-4127-8418-c924eb1aa3f1)

- **Return Reminder Notification**: Sent one day before the return date, reminding the user to prepare for returning the rented item(s) and notifying them that additional charges will apply if the items are not returned on time.

![ReturnReminder](https://github.com/user-attachments/assets/28c3f2bd-37c1-4f79-bb5c-72b31547ee58)

---

## API Documentation
For detailed documentation including all endpoints, request/response formats, authentication methods, and examples, please visit the [Postman Docs](https://documenter.getpostman.com/view/37751725/2sAY52begC). OR see the swagger after running **node api.js**  [Swagger Docs](https://app.swaggerhub.com/apis/JOODHAMDALLAH12/RentItOut-Documentation/1.0.0).
Example of the Swagger Documentation interface showing endpoints and their details:

![swagger](https://github.com/user-attachments/assets/4264dae0-b16c-42a3-9eef-ba5853867a19)

---

## UML Diagram
![image](https://github.com/user-attachments/assets/6340e0d5-5184-4e04-8cf0-2b4dd46b5a86)

