---

### **Welcome to the RentItOut Wiki!**

---

### **Introduction**

Our main goal for this project was to create a robust and scalable backend for **RentItOut**, a platform where users can rent out everyday items they own but rarely use. We aimed to design a well-structured application that is both reliable and easy to extend, following organized design patterns and best practices.

**RentItOut** is built using a **layered architecture** that includes **Model-View-Controller (MVC)** as well as a dedicated **Service layer**. This layered approach allows us to clearly separate concerns and responsibilities within the application:
- **Controllers** manage incoming requests and direct them to the appropriate services.
- **Services** handle business logic, interacting with models and performing data manipulation independently of the controllers.
- **Models** define the data structure and represent the database schema.

This structure not only provides a clean and modular codebase but also enhances **reusability** and **maintainability** by encapsulating business logic within the service layer, making it easier to modify or extend features without impacting the entire application.

In addition, **RentItOut** relies on **RESTful APIs** to enable efficient communication between client and server, following standard web protocols to allow seamless integration with other systems.

---

### **File Structure**
Here’s an overview of the directory structure we used for RentItOut:

![image](https://github.com/user-attachments/assets/b65efbd4-b5bc-449b-b026-ea909e857bf2)

The # **config** folder contains essential configuration files that establish connections, manage database setup, and control environment settings. These configurations are crucial for the smooth functioning of the RentItOut platform, especially in ensuring reliable database interactions and flexible environment handling. Here’s an overview of each file:

 -- **database.js**
     This file is responsible for defining the MySQL database connection settings and establishing a connection to the database. We utilize mysql2 as our 
     database client and load environment variables using dotenv to keep sensitive information (e.g., database credentials) outside of the codebase.

 --**migrate.js**
     This script handles database migrations. Migrations help automate the creation and modification of tables and other database objects. Running this 
     file will set up the required schema for the RentItOut project.

 --**seed.js**
    The seed.js file populates the database with initial data, which is helpful for testing or setting up sample data. It includes predefined entries for 
    roles, users, categories, and items, among other entities, allowing you to quickly prepare a functioning database with realistic data.

 --**droptables.js**
   droptables.js drops all tables from the database, ensuring a clean slate. This is especially useful during development when you need to reset the 
   database structure without retaining previous data.

 --**clearrecords.js**
   This script is responsible for clearing records from all tables without dropping the tables themselves. It’s useful for situations where you want to 
   retain the structure but remove all data, allowing for quick resets without affecting schema design.

## models
This folder holds the data models that represent different entities in our database. Each model is defined using Sequelize ORM to simplify database operations and enforce schema consistency. Key models include User, Item, Category, Rental, Review, and ReturningItem.

## controllers
Controllers are responsible for handling requests, processing data, and sending appropriate responses. Each controller aligns with a specific model or feature in the application:

UserController: Manages user account actions, authentication, and profile updates.
ItemController: Handles item creation, updating, listing, and deletion.
RentalController: Manages rental processes, including creating and updating rentals.
CategoryController: Organizes items into specific categories for easy filtering.
ReturningItemController: Handles the returning process, calculating charges and refunds.
routes
The routes folder defines HTTP endpoints and links each to a specific controller method. Routes provide the entry points for API calls, directing requests to the correct functionality based on the URL and HTTP method.

middleware
This folder contains middleware functions that are used to manage authentication, logging, or other request-specific tasks. For example:

auth.js: Validates user sessions and permissions.
logger.js: Logs request data for monitoring and debugging.
public
Public hosts static assets like CSS, JavaScript, and images. While RentItOut focuses on backend development, static files may still be served to enhance API documentation or provide user guides.

db_associations
This folder defines the relationships between models, such as User-Item, Item-Category, Rental-ReturningItem, ensuring that foreign keys are correctly set up and maintained for data integrity.

utils
Utility modules used across the application, including helper functions for date calculations, error handling, or data formatting.
