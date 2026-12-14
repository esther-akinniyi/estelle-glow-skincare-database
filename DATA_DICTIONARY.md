# Estelle Glow Skincare – Data Dictionary

## Overview

This data dictionary documents the structure, field definitions, data types, primary keys, and foreign keys of the Estelle Glow Skincare relational database developed using Microsoft Access.

## Database Summary

| Attribute | Details |
|---|---|
| Database Management System | Microsoft Access |
| Number of Tables | 3 |
| Total Fields | 22 |
| Total Sample Records | 34 |
| Primary Keys | 3 |
| Foreign Keys | 2 |
| Data Source | Fictional academic dataset |

## 1. Customers Table

**Purpose:** Stores customer information, contact details, and loyalty membership status.

| Field Name | Data Type | Key | Description |
|---|---|---|---|
| CustomerID | AutoNumber | Primary Key | Unique identifier assigned to each customer |
| FirstName | Short Text | — | Customer's first name |
| LastName | Short Text | — | Customer's last name |
| Email | Short Text | — | Customer's email address |
| PhoneNumber | Short Text | — | Customer's telephone number |
| City | Short Text | — | Customer's city of residence |
| LoyaltyStatus | Short Text | — | Customer's loyalty membership level |

## 2. Products Table

**Purpose:** Stores product information, pricing, and inventory details.

| Field Name | Data Type | Key | Description |
|---|---|---|---|
| ProductID | AutoNumber | Primary Key | Unique identifier assigned to each product |
| ProductName | Short Text | — | Name of the skincare product |
| Category | Short Text | — | Product classification |
| Brand | Short Text | — | Product brand name |
| UnitPrice | Currency | — | Selling price per unit |
| StockQuantity | Number | — | Current inventory quantity |
| ReorderLevel | Number | — | Inventory threshold for replenishment |

## 3. Finances Table

**Purpose:** Stores financial transactions and connects customer records with product sales.

| Field Name | Data Type | Key | Description |
|---|---|---|---|
| TransactionID | AutoNumber | Primary Key | Unique identifier assigned to each transaction |
| CustomerID | Number | Foreign Key | References CustomerID in the Customers table |
| ProductID | Number | Foreign Key | References ProductID in the Products table |
| TransactionDate | Date/Time | — | Date of the sales transaction |
| QuantitySold | Number | — | Number of product units sold |
| TotalAmount | Currency | — | Total monetary value of the transaction |
| PaymentMethod | Short Text | — | Method used to complete payment |
| PaymentStatus | Short Text | — | Current payment status of the transaction |

## 4. Database Relationships

| Parent Table | Primary Key | Child Table | Foreign Key | Relationship |
|---|---|---|---|---|
| Customers | CustomerID | Finances | CustomerID | One-to-Many |
| Products | ProductID | Finances | ProductID | One-to-Many |

Referential integrity is enforced between the related tables to maintain consistent relationships and prevent invalid references.

## 5. Business Rules

- Each customer has a unique CustomerID.
- Each product has a unique ProductID.
- Each transaction has a unique TransactionID.
- A customer can have multiple financial transactions.
- A product can appear in multiple financial transactions.
- Transaction amounts are expected to equal the quantity sold multiplied by the applicable unit price.
- Products are identified for replenishment when StockQuantity is less than or equal to ReorderLevel.

## 6. Data Quality and Integrity

The database demonstrates the following data management practices:

- Unique record identification using primary keys.
- Relational data management using foreign keys.
- Referential integrity between related tables.
- Appropriate data type selection.
- Consistent date and currency formatting.
- Conditional filtering through database queries.
- Structured data entry through Microsoft Access forms.

## 7. Relevance to Healthcare Data Management

The data documentation and relational database principles demonstrated in this project are transferable to healthcare and clinical data management, including:

- Patient and encounter data management.
- Clinical data dictionary development.
- Data standardization and documentation.
- Data quality assessment.
- Relational database design.
- Data integrity and consistency.
- Healthcare reporting and analytics.

## 8. Data Privacy

All records used in this database are fictional and were created for academic and professional portfolio purposes. No real customer or patient information is included.

## Author

**Esther Akinniyi**

Clinical Data Management | Healthcare Data Analytics | SQL | Microsoft Access | Excel | Statistics

[Return to Project README](README.md)
