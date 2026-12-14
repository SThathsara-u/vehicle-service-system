# Vehicle Service Management System – Backend

REST API for a vehicle service centre, developed as a group project for the Internet and Web Technologies (IWT) module at SLIIT. It supports customer accounts, vehicles, service bookings, service packages, spare parts inventory, suppliers, staff and customer reviews.

## Features

- User registration and login with JWT access and refresh tokens, password hashing (bcrypt) and request validation (Yup)
- Customer vehicle records
- Service appointment booking
- Service packages and package bookings
- Spare parts inventory and supplier management
- Employee management
- Customer reviews and service help requests
- Email notifications (Nodemailer)

## Technologies

- Node.js and Express
- MongoDB with Mongoose
- JSON Web Tokens, bcrypt, cookie-parser, CORS
- Yup, Nodemailer

## Getting started

~~~bash
cd backend
npm install
~~~

Create a `.env` file in the `backend` folder:

~~~env
PORT=8000
MONGO_URL=<your MongoDB connection string>
OPENAI_API_KEY=<required only for the chat feature>
~~~

Start the server:

~~~bash
npm run start-dev   # development, with nodemon
npm start           # production
~~~

The API runs at `http://localhost:8000`.

## API endpoints

All endpoints are prefixed with `/api/v1`.

| Endpoint | Description |
|---|---|
| `/auth` | Registration, login and token refresh |
| `/users` | User accounts |
| `/vehicle` | Vehicles |
| `/booking` | Service bookings |
| `/package`, `/packageBooking` | Service packages and package bookings |
| `/inventory` | Spare parts inventory |
| `/supplier` | Suppliers |
| `/employee` | Employees |
| `/review` | Customer reviews |
| `/service-help-requests` | Service help requests |
| `/email` | Email notifications |

## Project structure

~~~
backend/
  Controllers/   Request handlers
  Routes/        Express routes
  models/        Mongoose schemas
  Middleware/    Token verification and schema validation
  Validations/   Yup validation schemas
  Token/         JWT generation
  Utils/         Response helpers
  index.js       Application entry point
~~~

## Contributors

Developed by a SLIIT student team. Repository maintained by [Saveen Thathsara](https://github.com/SThathsara-u).
