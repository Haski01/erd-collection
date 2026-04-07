# 🏋️ Online Fitness Coaching Platform – ER Diagram Design

## 📌 Overview

This repository contains the **Entity Relationship (ER) Diagram design** for an **online fitness coaching platform** used by fitness influencers and trainers to manage their coaching business.

The system is designed for an **online coaching ecosystem**, not a traditional gym management system. It supports online consultations, long-term coaching programs, subscriptions, progress tracking, and trainer-client interactions.

---

## 🎯 Problem Statement

A fitness influencer initially coaches people through Instagram DMs and video calls. As the business grows, they need a structured platform to:

- Onboard clients
- Sell fitness plans and coaching programs
- Manage subscriptions and payments
- Schedule consultations and live sessions
- Track client progress (weight, measurements, check-ins)
- Store trainer feedback and notes

---

## 🛠 What Was Designed

We designed a **normalized ER Diagram** that models:

- Trainers and Clients
- Fitness Plans / Programs
- Client subscriptions to plans
- Payments and subscription lifecycle
- Online sessions and consultations
- Weekly check-ins and progress tracking
- Trainer feedback on client progress

The design is **scalable, practical, and industry-oriented**.

---

## 🧱 Core Entities

### 1️⃣ User
Stores common information for all platform users.

- Both trainers and clients are users
- Role decides platform behavior

**Key Fields:**
- `user_id (PK)`
- `name, email, phone`
- `role (trainer/client)`

---

### 2️⃣ Trainer
Contains trainer-specific details.

**Relationship:**
- One trainer is one user
- One trainer can handle many clients

---

### 3️⃣ Client
Contains client-specific health and profile information.

**Relationship:**
- One client is one user
- A client can buy multiple plans over time

---

## 📦 Plans & Subscriptions

### 4️⃣ Plan / Program
Represents coaching plans created by trainers.

**Key Concepts:**
- One trainer can create many plans
- One plan can be purchased by many clients

---

### 5️⃣ Subscription
Acts as a **bridge table** between Client and Plan.

**Why Subscription Table?**
- A client may purchase multiple plans over time
- Each subscription has its own start, end, and status

---

## 💳 Payments

### 6️⃣ Payment
Tracks financial transactions related to subscriptions.

**Design Choice:**
- One subscription can have multiple payments (installments, renewals)

---

## 📅 Sessions & Consultations

### 7️⃣ Session
Stores live interactions such as:
- One-time consultations
- Live training sessions

Clients may:
- Join only consultations
- Or participate in full coaching sessions

---

## 📊 Progress Tracking

### 8️⃣ Check-In
Stores periodic progress updates submitted by clients.

**Includes:**
- Weight
- Measurements
- Client notes

⚠️ Progress data is **not stored in the User table**, ensuring clean design.

---

### 9️⃣ Trainer Feedback
Stores trainer’s response and guidance for each check-in.

**Purpose:**
- Keeps coaching communication structured
- Enables progress history tracking

---

## 🔗 Key Relationships & Cardinality

| Relationship | Cardinality |
|-------------|------------|
| User → Trainer | 1 : 1 |
| User → Client | 1 : 1 |
| Trainer → Plan | 1 : Many |
| Client → Subscription | 1 : Many |
| Plan → Subscription | 1 : Many |
| Subscription → Payment | 1 : Many |
| Trainer → Session | 1 : Many |
| Client → Session | 1 : Many |
| Subscription → Check-In | 1 : Many |
| Check-In → Trainer Feedback | 1 : 1 |

---

## 🧠 Design Principles Used

- Proper **normalization**
- Separation of concerns
- Avoiding data redundancy
- Many-to-many relationships resolved using bridge tables
- Scalable for future features (diet plans, workout plans, analytics)

---

## 🚀 Future Enhancements (Optional)

- Workout plan & diet plan entities
- Automated reminders for check-ins
- Progress analytics & charts
- Multi-trainer teams
- Referral & discount system

---

## ✅ Conclusion

This ER Diagram provides a **clean, real-world database foundation** for an online fitness coaching platform. It supports multiple trainers, multiple clients, flexible subscriptions, and detailed progress tracking — making it suitable for both academic use and real product development.

---

📌 *This project focuses only on database design. No SQL queries or application code is included.*