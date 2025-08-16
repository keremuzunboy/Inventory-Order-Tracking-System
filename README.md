# 📦 Inventory & Order Tracking System

> ⚠️ Because this project was developed specifically for a company, the source code and project files (.mpk) are not being shared for confidentiality reasons.

## 📝 About the Project

 Low-Code Business Application** developed with **Mendix** to manage inventory, track orders, and generate invoices for small-to-medium sized businesses.

---

## 🚀 Features

## User Authentication & Role Management**
  - Admin, Warehouse Staff, and Customer roles
  - Role-based page visibility and access

## Inventory Management**
  - Add, update, delete products
  - Track stock levels in real-time
  - Low stock alerts

## Order Management**
  - Create and process customer orders
  - Update order status (Pending, Shipped, Delivered)

## Document Generation**
  - Generate PDF invoices directly from Mendix
 
## Data Import & Export**
  - Import products from Excel
  - Export order data to Excel for reporting

## Responsive UI**
  - Optimized for desktop, tablet, and mobile (Atlas UI)

## 🛠️ Tech Stack

- **Platform:** Mendix 9.x
- **Database:** Mendix built-in PostgreSQL
- ### Integrations:**
  - Excel Importer & Exporter module
  - PDF Document Generation
- **UI Framework:** Atlas UI



## 📂 Project Structure

- **Domain Model:**  
  - `Product` entity (name, SKU, quantity, price)
  - `Order` entity (order date, customer, status)
  - `OrderLine` entity (quantity, price, linked to Product)

- **Microflows:**  
  - Create/Update Product
  - Process Order
  - Generate PDF Invoice

- **Pages:**  
  - Inventory List & Detail Pages
  - Order List & Detail Pages
  - Reports Page


![Inventory Deshboard](https://github.com/user-attachments/assets/eacb9378-9c99-4e1b-bebc-1e238751914f)
![order list](https://github.com/user-attachments/assets/d306e540-d502-42e0-bf35-56eed883f697)
![Reports](https://github.com/user-attachments/assets/6c32f569-0a80-4259-b252-124fd5af18ac)
<img width="614" height="866" alt="Invoice PDF" src="https://github.com/user-attachments/assets/46d83a27-231e-486f-9d5a-c14988fb2a1c" />
