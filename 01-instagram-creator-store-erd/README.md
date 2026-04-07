# Instagram Thrift & Handmade Store – ER Diagram Design

## 📌 Project Overview
This project focuses on designing a **database ER (Entity–Relationship) diagram** for an Instagram-based store that sells **thrifted fashion items** and **handmade products**.  
The goal is to create a **practical, normalized, and scalable database model** that reflects how small Instagram businesses operate and grow over time.

Unlike a generic e-commerce model, this design carefully handles the difference between:
- **Unique thrift items** (single-piece inventory)
- **Handmade products** (multiple units available)

---

## 🎯 Problem Statement
A small creator initially manages orders through Instagram DMs and WhatsApp. As the business grows, manual handling becomes inefficient.  
The owner needs a database design to:
- Manage products and stock
- Track customers and their order history
- Handle payments and delivery status
- Support both unique and reusable inventory items

---

## 🧩 Key Design Goals
- Support **two types of products**: Thrifted and Handmade
- Track **inventory quantity** correctly
- Allow **one customer to place multiple orders**
- Allow **one order to contain multiple products**
- Store **payment** and **shipping** details separately
- Keep the database **clean, normalized, and extensible**

---

## 🏗️ Entities in the ER Diagram

### 1. Customer
Stores customer information such as name, contact details, and address.

**Key Attributes**
- customer_id (PK)
- name
- phone_number
- email
- address

---

### 2. Product
Stores common information for all products sold by the store.

**Key Attributes**
- product_id (PK)
- product_name
- category
- price
- size
- color
- condition
- product_type_id (FK)

The `condition` attribute is especially important for thrift items, where product quality varies.

---

### 3. Product_Type
Identifies whether a product is **Thrifted** or **Handmade**.

**Key Attributes**
- product_type_id (PK)
- type_name (Thrifted / Handmade)

This avoids data duplication and keeps the design normalized.

---

### 4. Inventory
Tracks stock availability for each product.

**Key Attributes**
- inventory_id (PK)
- product_id (FK, UNIQUE)
- quantity_available

Design logic:
- Thrift item → quantity = 1
- Handmade item → quantity ≥ 1

The relationship between Product and Inventory is **one-to-one**.

---

### 5. Order
Stores order-level information placed by customers.

**Key Attributes**
- order_id (PK)
- customer_id (FK)
- order_date
- total_amount
- order_status

A customer can place **multiple orders**.

---

### 6. Order_Item
A junction table to resolve the **many-to-many** relationship between Order and Product.

**Key Attributes**
- order_item_id (PK)
- order_id (FK)
- product_id (FK)
- quantity
- price_at_order_time

---

### 7. Payment
Stores payment-related information for each order.

**Key Attributes**
- payment_id (PK)
- order_id (FK)
- payment_method
- payment_status
- payment_date

Each order is associated with **one payment record**.

---

### 8. Shipping
Stores delivery and shipping details.

**Key Attributes**
- shipping_id (PK)
- order_id (FK)
- shipping_address
- shipping_status
- tracking_number
- shipped_date
- delivered_date

Shipping is maintained separately to keep the design modular.

---

## 🔗 Relationships Summary

- Customer → Order : **One-to-Many**
- Order → Product : **Many-to-Many** (via Order_Item)
- Product → Inventory : **One-to-One**
- Product → Product_Type : **Many-to-One**
- Order → Payment : **One-to-One**
- Order → Shipping : **One-to-One**

---

## ✅ Why This Design Works Well
- Handles **unique thrift items** correctly
- Supports **bulk handmade inventory**
- Prevents data redundancy
- Easy to scale for future features (warehouses, returns, reviews)
- Suitable for both **academic ER modeling** and **real-world implementation**

---

## 🚫 What This Project Does NOT Include
- SQL queries
- Backend or frontend implementation
- Payment gateway integration
- UI design

This repository focuses **only on database design**.

---

## 📈 Possible Future Enhancements
- Multiple warehouse inventory
- Product images table
- Return & refund management
- Reviews and ratings
- Supplier or batch tracking

---

## 👤 Author
Designed by **Asad**  
For learning, academic use, and real-world database modeling practice.

---

## ⭐ If you find this useful
Feel free to star ⭐ the repository and use it as a reference for:
- ER diagram practice
- System design learning
- College projects
- Interview preparation