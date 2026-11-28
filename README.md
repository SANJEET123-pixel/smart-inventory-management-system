# Smart Inventory Management System

A Python and MySQL-based application designed to manage product inventory, maintain stock records, and track sales transactions efficiently.

## Table of Contents

- [Project Overview](#project-overview)
- [Background and Motivation](#background-and-motivation)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Key Features](#key-features)
- [Technologies Used](#technologies-used)
- [System Workflow](#system-workflow)
- [Project Structure](#project-structure)
- [Database Design](#database-design)
- [Installation and Setup](#installation-and-setup)
- [Challenges and Limitations](#challenges-and-limitations)
- [Credits](#credits)

## Project Overview

The **Smart Inventory Management System** is a Python-based inventory and sales management application integrated with a MySQL database.

The system helps manage product information, maintain stock quantities, process sales transactions, and retrieve sales records through a menu-driven interface.

It uses Python for application logic and MySQL for storing and managing inventory and sales data.

## Background and Motivation

Inventory management is an essential part of retail businesses. Maintaining accurate product records, monitoring available stock, and tracking sales transactions helps businesses manage their daily operations effectively.

This project was developed to understand how Python and MySQL can work together to build a database-driven application.

It also provides practical experience with database connectivity, SQL queries, CRUD operations, and transaction management.

## Problem Statement

Managing product details and sales records manually can lead to data inconsistencies, calculation errors, and difficulties in tracking available inventory.

This project addresses these challenges by providing a centralized system to manage product records, update stock after sales, and maintain sales transaction history using a MySQL database.

## Objectives

- Develop a Python application connected to a MySQL database.
- Implement CRUD operations for product management.
- Maintain product details, categories, prices, and stock quantities.
- Process sales transactions and calculate total amounts.
- Automatically update inventory after successful sales.
- Store and retrieve sales transaction records.

## Key Features

### 1. Product Management

- **Add Product:** Add new products with product name, category, price, and quantity.
- **View Products:** Display all available products stored in the database.
- **Search Product:** Find product details using the product ID.
- **Update Product:** Modify product ID, price, and stock quantity.
- **Delete Product:** Remove product records from the inventory.

### 2. Sales Management

- **Sell Product:** Process product sales using the product ID and required quantity.
- **Price Calculation:** Calculate the total amount based on product price and quantity sold.
- **Stock Validation:** Check available stock before processing a sale.
- **Automatic Stock Update:** Reduce product quantity after a successful sale.
- **Sales Recording:** Store sales details in the MySQL database.

### 3. Sales Tracking

- **View Sales:** Retrieve and display previously recorded sales transactions.
- **Transaction Details:** Display sale ID, product ID, quantity sold, total amount, and sale date.
- **Database Storage:** Maintain sales records for future reference.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development and business logic |
| MySQL | Relational database management |
| MySQL Connector/Python | Connecting Python with MySQL |
| SQL | Database creation, queries, and data manipulation |
| Git | Version control |
| GitHub | Source code hosting and project management |

## System Workflow

The application follows a menu-driven approach where users interact with the Python program to perform inventory and sales operations.

1. **User Interaction:** The user selects an operation from the main menu.
2. **Python Processing:** The selected function executes the required application logic.
3. **Database Connectivity:** Python connects to the MySQL database using MySQL Connector.
4. **SQL Operations:** SQL queries perform product insertion, retrieval, updating, deletion, and sales recording.
5. **Stock Management:** Available stock is checked and updated after successful sales.
6. **Sales Tracking:** Transaction details are stored and retrieved from the sales table.

### Application Architecture

```text
          User
           |
           v
     Python Main Menu
           |
           v
     Application Logic
       /          \
      v            v
 Inventory       Sales
 Management    Management
      |            |
      v            v
      MySQL Database
       /         \
  Products       Sales
```

## Project Structure

```text
smart-inventory-management-system/
│
├── main.py          # Main menu and application entry point
├── database.py      # MySQL database connection
├── database.sql     # Database and table creation
├── inventory.py     # Product management operations
├── sales.py         # Sales processing and sales history
└── README.md        # Project documentation
```

## Database Design

The project uses a MySQL relational database named `smart_inventory`.

### Products Table

Stores product information.

| Column | Description |
|---|---|
| product_id | Unique product identifier |
| product_name | Name of the product |
| category | Product category |
| price | Product selling price |
| quantity | Available stock quantity |

### Sales Table

Stores product sales transactions.

| Column | Description |
|---|---|
| sale_id | Unique sales transaction identifier |
| product_id | Reference to the products table |
| quantity_sold | Number of units sold |
| total_amount | Total sales amount |
| sale_date | Date and time of the transaction |

### Database Relationship

The `product_id` column in the sales table references the `product_id` column in the products table through a foreign key relationship.

This connects each sales transaction with its corresponding product.

## Installation and Setup

### Prerequisites

- Python 3.x
- MySQL Server
- MySQL Workbench (optional)
- Git
- Visual Studio Code or any Python IDE

### Step 1: Clone the Repository

```bash
git clone https://github.com/SANJEET123-pixel/smart-inventory-management-system.git
```

### Step 2: Navigate to the Project Directory

```bash
cd smart-inventory-management-system
```

### Step 3: Install Required Dependency

```bash
pip install mysql-connector-python
```

### Step 4: Set Up the Database

1. Open MySQL Workbench.
2. Open the `database.sql` file.
3. Execute the SQL script.
4. The script creates the `smart_inventory` database and the required tables.

### Step 5: Configure Database Connection

Open `database.py` and update the MySQL connection details with your local credentials.

### Step 6: Run the Application

```bash
python main.py
```

### Step 7: Select an Operation

Use the displayed menu to add products, view inventory, search products, update or delete records, process sales, and view sales history.

## Challenges and Limitations

- Establishing connectivity between Python and MySQL.
- Understanding SQL queries and database relationships.
- Implementing CRUD operations for inventory management.
- Maintaining accurate stock quantities after sales.
- Validating product availability before processing transactions.
- The current application uses a command-line interface.
- Database credentials are configured directly in the connection file.

## Credits

**Developed by:** Sanjeet Ambavale

**GitHub:** [SANJEET123-pixel](https://github.com/SANJEET123-pixel)

**Project Repository:** [Smart Inventory Management System](https://github.com/SANJEET123-pixel/smart-inventory-management-system)
