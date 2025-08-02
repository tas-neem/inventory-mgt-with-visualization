# Inventory Management System

This is a Java-based Inventory Management System with a graphical user interface (GUI) and integrated data visualization using JFreeChart. The application allows users to manage products, suppliers, customers, sales, purchases, users, and view various statistics and charts related to inventory and business operations.

## Features

- **Product Management:** Add, edit, delete, and view products in inventory.
- **Supplier Management:** Manage supplier information and track supplies.
- **Customer Management:** Manage customer details and purchase history.
- **Sales & Purchases:** Record sales and purchase transactions.
- **Current Stock:** View real-time stock levels.
- **User Management:** Manage application users and roles (Administrator/Employee).
- **User Logs:** Track user login/logout activity.
- **Data Visualization:** Interactive charts for revenue share, stock levels, customer purchases, and supplies by supplier using JFreeChart.
- **Authentication:** Secure login system for users.

## Technologies Used

- **Java Swing:** For building the GUI.
- **JFreeChart:** For data visualization and charting.
- **MySQL:** As the backend database.
- **FlatLaf:** For modern UI look and feel.
- **JCalendar:** For date selection in forms.

## Project Structure

```
src/
  com/inventory/UI/         # GUI components (Dashboard, Pages, VisualizationBoard, etc.)
  com/inventory/DAO/        # Data Access Objects for database operations
  com/inventory/DTO/        # Data Transfer Objects
  com/inventory/Database/   # Database connection utilities
db/
  InventoryDB.sql           # Database schema
lib/
  *.jar                     # External libraries (JFreeChart, FlatLaf, etc.)
```

## Setup Instructions

1. **Clone the repository** and open the project in your preferred Java IDE (NetBeans/IntelliJ/Eclipse).
2. **Set up the database:**
   - Import the `db/InventoryDB.sql` file into your MySQL server.
   - Update database credentials in `lib/DBCredentials.xml` if needed.
3. **Add libraries:**
   - Ensure all JAR files in the `lib/` directory are added to your project's classpath.
4. **Build and run:**
   - Build the project and run the main application (typically `Dashboard.java`).

## Usage

- Log in with your credentials.
- Use the navigation menu to access different modules: Products, Suppliers, Customers, Sales, Purchases, Stock, Users, Logs, and Visualization Board.
- The **Visualization Board** provides interactive charts for business insights.
