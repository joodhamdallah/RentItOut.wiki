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
Controllers are responsible for handling requests, processing data, and sending appropriate responses. Each controller aligns with a specific model or feature in the application:

UserController: Manages user account actions, authentication, and profile updates.
ItemController: Handles item creation, updating, listing, and deletion.
RentalController: Manages rental processes, including creating and updating rentals.
CategoryController: Organizes items into specific categories for easy filtering.
ReturningItemController: Handles the returning process, calculating charges and refunds.
DiscountController: Manages discount codes and promotional offers by allowing the creation, deletion, and updating of discounts (e.g., percentage, description), as well as retrieving discount details by ID or listing all discounts.
Applies discounts to rentals or user purchases.
FeedbackController
Description: Handles feedback and reviews submitted by users.
Facilitates the creation of feedback on rented items.
Retrieves all feedback for an item or a specific user.
Allows users to update or delete their feedback.
Aggregates feedback to display ratings or reviews.
BillController
Description: Manages billing information and payment processes.
Handles the creation of bills for rentals.
Manages the payment status for each bill.
Supports retrieval of billing history for users.
Facilitates the cancellation of unprocessed bills.
ProfitController
Description: Manages the platform’s profit tracking and financial reports.
Tracks and generates reports on platform revenue.
Manages and displays profits related to rented items and fees.
Supports financial breakdowns by item or category.
Provides profit summaries and historical data.
PaymentController
Description: Handles payment processing and transactions.
Manages the creation and processing of payment transactions.
Facilitates payment confirmation and receipt generation.
Updates the payment status based on successful or failed transactions.
Retrieves payment history for users or rentals.

-**routes**
The routes folder defines HTTP endpoints and links each to a specific controller method. Routes provide the entry points for API calls, directing requests to the correct functionality based on the URL and HTTP method.

- **middleware**
This folder contains middleware function that are used to manage authentication For example: authMiddleware.js: Validates user tokens and permissions.

public
Public hosts static assets like CSS, JavaScript, and images. While RentItOut focuses on backend development, static files may still be served to enhance API documentation or provide user guides.

- **utils**
Utility modules used across the application, including helper functions for date calculations, error handling, or data formatting.
