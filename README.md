

# 🏬 Store Rating App

A full-stack web application that allows users to discover stores and submit 1–5 star ratings. The system supports multiple user roles with dedicated dashboards and permissions.

---

## ⚙️ Tech Stack

**Frontend:** React.js
**Backend:** Node.js (Express.js)
**Database:** MySQL

---

# 🔑 User Roles & Access

---

## 🛠️ **System Administrator**

* Add new stores, normal users, and admin users
* Access dashboard showing total users, stores, and submitted ratings
* View and filter users/stores (Name, Email, Address, Role)
* Manage all data across the platform
* Logout functionality

---

## 👤 **Normal User**

* Sign up and log in
* View all registered stores
* Search stores by **Name** or **Address**
* Submit ratings (1–5 stars)
* Update their password
* Edit/update their previous rating
* Logout functionality

👉 *Normal users can start immediately by signing up.*

---

## 🏪 **Store Owner**

* Log in and update password
* Access a dashboard showing:

  * List of users who rated their store
  * Average rating of their store
* Logout functionality

---

# 📋 Features

* 🔐 **Single Login System** with role-based dashboards
* 🏘️ **Store Listing** with Name, Address, and Overall Rating
* ⭐ **Rating System**: Users can add & update ratings
* 🧑‍💼 **Admin Management** of Users, Stores, and Roles
* ✔️ **Strong Form Validations** for Name, Email, Password, and Address
* 📊 **Dynamic UI** with filtering, sorting, and clean dashboards

---

# 🛠️ Setup Instructions

## 📦 Backend

```bash
cd server
npm install
npm start
```

---

## 💻 Frontend

```bash
cd client
npm install
npm run dev
```


