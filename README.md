<div align="center">

# 🚗 Vehicle Service Management System (Backend)

**REST API for a vehicle service centre: customer bookings, service packages, inventory, suppliers, staff and reviews.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

</div>

---

## 📌 Overview

This is the backend of our second-year **Internet & Web Technologies (IWT)** team project at **SLIIT**. It gives a vehicle service centre one system for customers, bookings, service packages, stock and staff.

## ✨ Features

| Module | What it does |
|---|---|
| 🔐 Authentication | Register and log in with JWT access and refresh tokens, hashed passwords (bcrypt), Yup validation |
| 👤 Users | Customer profiles and account management |
| 🚘 Vehicles | Register and manage customer vehicles |
| 📅 Bookings | Book service appointments |
| 📦 Service packages | Create service packages and book them |
| 🧰 Inventory | Track spare parts and stock |
| 🚚 Suppliers | Manage supplier details |
| 👷 Employees | Manage service centre staff |
| ⭐ Reviews | Customer ratings and feedback |
| 🆘 Service help requests | Customers ask for help with a service issue |
| ✉️ Email | Notification emails with Nodemailer |

## 🛠️ Tech Stack

- **Runtime:** Node.js, Express
- **Database:** MongoDB with Mongoose
- **Security:** JSON Web Tokens, bcrypt, cookie-parser, CORS
- **Validation:** Yup
- **Email:** Nodemailer

## 🚀 Getting Started

~~~bash
cd backend
npm install
~~~

Create a `.env` file in `backend/`:

~~~env
PORT=8000
MONGO_URL=your_mongodb_connection_string
OPENAI_API_KEY=your_openai_key   # only if you use the chat feature
~~~

Then start the server:

~~~bash
npm run start-dev   # with nodemon
# or
npm start
~~~

The API runs on **http://localhost:8000**.

## 🔗 API Routes

All routes start with `/api/v1`:

| Route | Purpose |
|---|---|
| `/auth` | Register, login, token refresh |
| `/users` | User accounts |
| `/vehicle` | Vehicles |
| `/booking` | Service bookings |
| `/package` · `/packageBooking` | Service packages and package bookings |
| `/inventory` | Spare parts stock |
| `/supplier` | Suppliers |
| `/employee` | Staff |
| `/review` | Reviews |
| `/service-help-requests` | Help requests |
| `/email` | Email notifications |

## 📁 Project Structure

~~~
backend/
├── Controllers/     # Request handlers for each module
├── Routes/          # Express routers
├── models/          # Mongoose schemas
├── Middleware/      # Token checks and schema validation
├── Validations/     # Yup schemas
├── Token/           # JWT generation
├── Utils/           # Response helpers
└── index.js         # App entry point
~~~

## 👥 Team

Built as a SLIIT IWT group project. Repository maintained by **[Saveen Thathsara](https://github.com/SThathsara-u)**.
