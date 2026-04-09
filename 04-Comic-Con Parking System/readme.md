# Comic-Con India – Multi-Zone Event Parking Management System (ER Diagram)

## ER Diagram
<img width="3456" height="1633" alt="parking-system-erd" src="https://github.com/user-attachments/assets/00e22106-0428-4854-82f5-25d75777d671" />

## 📌 Project Overview

This project focuses on **designing a database using an Entity-Relationship (ER) Diagram** for a **large-scale event parking system** such as **Comic-Con India**, where thousands of visitors arrive across multiple days using different types of vehicles.

The goal is to model a **robust, scalable, and real-world parking system** that can handle:
- Multiple vehicle types
- Reserved parking categories
- Multi-zone & multi-level parking
- Entry and exit tracking
- Parking fee calculation
- Payment management

> ⚠️ This repository contains **only database design (ERD)** — no backend, frontend, or SQL implementation.

---

## 🏟️ Problem Statement

A large convention venue hosts Comic-Con India events including:
- Anime screenings
- Cosplay competitions
- Gaming showcases
- Creator meetups
- Merchandise zones
- Panel discussions

The venue has a **structured parking facility** divided into:
- Multiple **zones**
- Multiple **levels**
- Reserved spots for **VIPs, exhibitors, cosplayers, staff, and EV vehicles**

The system must digitally track parking operations efficiently.

---

## 🎯 Objectives

The database design should answer:
- Which vehicles entered the parking facility?
- What type of vehicle entered?
- Which parking spot was assigned?
- Which zone and level does the spot belong to?
- Was the spot reserved for a special category?
- Entry and exit timestamps
- Ticket issued for the parking session
- Parking fee and payment status
- Current vehicles parked inside the venue
- Parking availability across zones and levels

---

## 🧱 Core Design Concept

The system is **session-driven**, not vehicle-driven.

- A **vehicle can enter multiple times**
- A **parking spot can be reused across sessions**
- Each parking visit is tracked as a **Parking Session**
- **Tickets and payments are linked to sessions**
- **Access categories** define eligibility and reservations

---

## 🗂️ Entities & Their Purpose

### 🚗 Vehicle
Stores details of vehicles entering the parking facility.

### 🚘 Vehicle_Category
Defines vehicle types such as Bike, Car, SUV, Cab, EV.

### 🎟️ Access_Category
Represents special access levels:
- General
- Cosplayer
- Exhibitor
- Creator
- VIP
- Staff
- EV Charging

### 🅿️ Parking_Zone
High-level division of parking areas.

### 🏢 Parking_Level
Levels within each parking zone.

### 📍 Parking_Spot
Actual parking spaces with:
- Vehicle type compatibility
- Reserved access category
- EV charging support

### ⏱️ Parking_Session (Core Entity)
Tracks:
- Vehicle entry & exit
- Assigned parking spot
- Session status (ACTIVE / COMPLETED)

### 🎫 Parking_Ticket
Generated at vehicle entry and linked one-to-one with a parking session.

### 💳 Payment
Records parking fee details and payment status.

---

## 🔗 Entity Relationships (Summary)

- One **Vehicle** → Many **Parking Sessions**
- One **Parking Spot** → Many **Parking Sessions**
- One **Zone** → Many **Levels**
- One **Level** → Many **Parking Spots**
- One **Parking Session** → One **Parking Ticket**
- One **Parking Session** → Zero or One **Payment**
- One **Access Category** → Many **Sessions & Spots**

---

## 📊 Key Features Supported

✔ Multi-day event parking  
✔ Multiple vehicle categories  
✔ Reserved & special-access parking  
✔ EV charging spots  
✔ Accurate parking availability  
✔ Real-time parked vehicle tracking  
✔ Clean separation of responsibilities  
✔ Scalable & industry-standard ER design  

---

## 🔍 How Availability Is Tracked

A parking spot is considered **available** if:
- It is **not linked** to an ACTIVE parking session

---

## 💰 Parking Fee & Payment Logic

- Parking duration is calculated using **entry & exit timestamps**
- Charges can be computed externally based on time rules
- Payments are recorded per parking session

---

## 🚀 Future Enhancements (Optional)

- Dynamic pricing rules
- Entry/exit gate tracking
- Staff authorization checks
- Real-time parking dashboards
- QR-based ticket scanning

---

## 🛠️ Scope of This Repository

✔ ER Diagram Design  
✔ Entity & relationship explanation  

❌ No SQL scripts  
❌ No backend or frontend  
❌ No deployment  

---

## 🧠 Designed By

**Asad**  
Senior-level database design practice project  
Focused on real-world event management systems

---

⭐ If you found this design helpful, feel free to star the repository!
