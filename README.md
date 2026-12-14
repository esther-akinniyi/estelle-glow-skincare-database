# Estelle Glow Skincare – Database Management System

## Project Overview

Estelle Glow Skincare is a relational database management system designed and developed using Microsoft Access as a semester project at Collin College.

The project focuses on managing customer information, product records, and financial transactions within a centralized database. It demonstrates the practical application of relational database design, data integrity, data retrieval, and business reporting.

## Project Objectives

- Design a structured relational database.
- Centralize customer, product, and financial information.
- Establish relationships between database tables.
- Maintain data accuracy and consistency through referential integrity.
- Develop user-friendly forms for data entry.
- Create queries for data retrieval and analysis.
- Generate reports to support business decision-making.

## Tools and Technologies

- Microsoft Access
- Relational Database Management
- Entity Relationship Diagrams (ERDs)
- Microsoft Word – Database Documentation

## Database Structure

The database consists of three relational tables containing a total of 22 fields.

| Table | Number of Fields | Purpose |
|---|---:|---|
| Customers | 7 | Stores customer information |
| Products | 7 | Stores product information |
| Finances | 8 | Manages financial transactions |
| Total | 22 | |

## Database Relationships

The database uses primary and foreign keys to establish relationships between tables.

- Customers.CustomerID → Finances.CustomerID
- Products.ProductID → Finances.ProductID

Both relationships follow a one-to-many structure with referential integrity.

### Entity Relationship Diagram

The database contains two one-to-many relationships with referential integrity enforced.

![Estelle Glow Skincare Database Relationships](database-relationships.png)


## Key Database Features

### 1. Tables and Data Management

- Structured relational tables
- Appropriate field properties and data types
- Primary and foreign keys
- Organized customer, product, and financial records
- Referential integrity

### 2. Forms

- Customized customer data entry form
- User-friendly data entry interface
- Structured customer record management
- Improved accessibility of customer information


### 3. Queries

- SQL queries using INNER JOIN
- Customer and product sales analysis
- Customer transaction history retrieval
- Low-stock inventory identification
- Conditional filtering and data sorting
- Relational data retrieval and analysis


### 4. Reports

- Organized business reports
- Grouped records
- Calculated totals
- Professional report formatting
- Page numbering

### 5. Database Maintenance

- Database organization
- Data integrity management
- Compact and Repair Database

## Technical Skills Demonstrated

- Relational Database Design
- Database Relationship Management
- Entity Relationship Modeling
- Data Organization
- Data Validation and Integrity
- Query Development
- Form Design
- Report Development
- Data Aggregation
- Database Documentation
- Microsoft Access

## Relevance to Healthcare Data Management

Although this project was developed for a skincare business, the database management principles are transferable to healthcare and clinical research environments.

These include:

- Managing structured records
- Maintaining accurate and consistent data
- Establishing relationships between datasets
- Supporting data quality and validation
- Retrieving information through database queries
- Generating reports for decision-making

The project provides a practical foundation for developing healthcare databases, clinical data management systems, and healthcare reporting solutions.

## Learning Outcomes

Through this project, I strengthened my understanding of relational database development, data integrity, database relationships, and information management.

I also gained practical experience in transforming business requirements into a structured database solution that supports efficient data entry, retrieval, analysis, and reporting.
## Database Screenshots

### 1. Database Tables

The database consists of three relational tables containing 22 fields and 34 fictional records.

#### Customers Table

Stores customer information, contact details, and loyalty status.

![Customers Table](screenshots/customers-table.png)

#### Products Table

Stores product information, pricing, stock quantities, and reorder levels.

![Products Table](screenshots/products-table.png)

#### Finances Table

Stores financial transactions, customer and product references, quantities sold, transaction amounts, and payment information.

![Finances Table](screenshots/finances-table.png)

### 2. Database Queries

The database includes three queries that demonstrate relational data retrieval, SQL joins, sorting, and conditional filtering.

#### CustomerProductSales Query

Combines data from the Customers, Products, and Finances tables using INNER JOIN and sorts transactions by date in descending order.

**Query Results**

![Customer Product Sales Query](screenshots/customer-product-sales-query.png)

**SQL View**

![Customer Product Sales SQL](screenshots/customer-product-sales-sql.png)

#### CustomerTransactionHistory Query

Retrieves customer transaction history, including transaction dates, quantities sold, total amounts, and payment status.

**Query Results**

![Customer Transaction History Query](screenshots/customer-transaction-history-query.png)

**SQL View**

![Customer Transaction History SQL](screenshots/customer-transaction-history-sql.png)

#### LowStockProducts Query

Identifies products whose stock quantities are less than or equal to their reorder levels.

The current dataset returns no matching records because all products have sufficient inventory.

**Query Results**

![Low Stock Products Query](screenshots/low-stock-products-query.png)

**SQL View**

![Low Stock Products SQL](screenshots/low-stock-products-sql.png)

### 3. Data Entry Form

#### CustomerEntryForm

A customized Microsoft Access form designed to provide a structured and user-friendly interface for entering, viewing, and managing customer records.

![Customer Entry Form](screenshots/customer-entry-form.png)

### 4. Database Report

#### ProductSalesReport

A structured sales report that presents customer transactions grouped by product, including product categories, transaction dates, quantities sold, sales amounts, and calculated product sales subtotals.

![Product Sales Report](screenshots/product-sales-report.png)


## Project Files

| File | Description |
|---|---|
| [Estelle_Glow_Skincare.accdb](Estelle_Glow_Skincare.accdb) | Completed Microsoft Access relational database |
| [database-relationships.png](database-relationships.png) | Database relationship diagram |
| [DATA_DICTIONARY.md](DATA_DICTIONARY.md) | Complete data dictionary documenting all 22 fields, data types, keys, relationships, and business rules |


## How to Use the Database

1. Download the Estelle_Glow_Skincare.accdb file.
2. Open the file using Microsoft Access on a Windows computer.
3. Explore the tables, queries, forms, and reports.
4. Navigate to Database Tools > Relationships to view the relational database structure.

## Data Privacy

Estelle Glow Skincare is a fictional business created for academic and portfolio purposes. The database contains fictional sample data and is intended for educational use.

## Author

**Esther Akinniyi**

Data Management Applications for Healthcare  
Collin College | Fall 2026

- [LinkedIn](https://www.linkedin.com/in/esther-akinniyi-022b2a41b/)
- [GitHub](https://github.com/esther-akinniyi)

---

*Academic portfolio project demonstrating practical database design and data management skills.*
