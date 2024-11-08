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
