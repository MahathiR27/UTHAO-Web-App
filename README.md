# UTHAO

*"You and your hunger, both will take off."*

UTHAO is one app for food ordering, table reservations and ride-hailing in Dhaka. Customers order food, book tables and request rides. Restaurants manage menus, offers and reservations. Drivers take ride and delivery jobs. Logins use a password plus an emailed one-time code.

![Node.js](https://img.shields.io/badge/Node.js-Express_4-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-47A248?logo=mongodb&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google_Maps-Places_+_Directions-4285F4?logo=googlemaps&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT_+_Email_OTP-000000?logo=jsonwebtokens)

<p align="center"><img src="docs/screenshots/menu.png" alt="Restaurant page with menu, offers and reviews" width="720"></p>

## Functional requirements

Adapted from the team's Software Requirements Specification (SRS). Only behaviour the current code implements is listed. Login, OTP and ride verification are covered under [Security design](#security-design).

| ID | Requirement | Role |
|---|---|---|
| FR‑1 | **Search destination:** pick pickup and destination on a Google Map with place suggestions (limited to Bangladesh). | Customer |
| FR‑2 | **Ride request:** see the driving route, distance, time and fare (৳50 base + ৳15/km + ৳2/min) before requesting. | Customer |
| FR‑3 | **Ride status:** follow a ride from requested → accepted → started → completed, or cancel it. | Customer |
| FR‑4 | **Ride accept:** see open ride requests and accept one; start and complete the trip. | Driver |
| FR‑5 | **Delivery jobs:** see confirmed food orders waiting for a rider, accept one and mark it delivered. | Driver |
| FR‑6 | **Email receipts:** a receipt with the fare or order total is emailed when a ride or delivery is completed. | Customer |
| FR‑7 | **Profiles:** view and edit profile details; drivers also keep car model, colour and plate. | All |
| FR‑8 | **Ratings and reviews:** rate drivers (1–5) after a ride; review restaurants for delivered orders. | Customer |
| FR‑9 | **Referral system:** generate a referral ID; new users who sign up with it get three promo codes by email. | Customer |
| FR‑10 | **Offers and promo codes:** restaurants run percentage offers on chosen items; customers apply promo codes at checkout. | Restaurant, Customer |
| FR‑11 | **Notifications:** in-app notifications (bell icon) for ride and order updates. | Customer, Driver |
| FR‑12 | **Restaurant profile and menu:** register a restaurant, set its cuisine and reservation limit, add and edit menu items. | Restaurant |
| FR‑13 | **Table booking:** reserve a table for a party size and date; the restaurant confirms or cancels, within its seat limit. | Customer, Restaurant |
| FR‑14 | **Browse and favourites:** search, sort by rating or name, filter by cuisine, and save favourite restaurants. | Customer |
| FR‑15 | **Cart and orders:** add items to a cart, remove them, confirm the order, and see ongoing activity and order history. | Customer |

## Screenshots

| Ride request: pickup (P), destination (D) and route | Ride status with the ride code |
|---|---|
| <img src="docs/screenshots/ride_request.png" alt="Ride request" width="400"> | <img src="docs/screenshots/ride_status.png" alt="Ride status" width="400"> |

| Driver: active ride, waiting for the customer's code | Driver: open ride requests |
|---|---|
| <img src="docs/screenshots/driver_active_ride.png" alt="Active ride" width="400"> | <img src="docs/screenshots/driver_requests.png" alt="Ride requests" width="400"> |

| Step 1: password | Step 2: emailed one-time code |
|---|---|
| <img src="docs/screenshots/login.png" alt="Login" width="400"> | <img src="docs/screenshots/otp.png" alt="OTP" width="400"> |

| Choose an account type | Customer dashboard |
|---|---|
| <img src="docs/screenshots/signup.png" alt="Sign-up" width="400"> | <img src="docs/screenshots/user_dashboard.png" alt="User dashboard" width="400"> |

| Browse restaurants | Restaurant dashboard |
|---|---|
| <img src="docs/screenshots/browse.png" alt="Browse" width="400"> | <img src="docs/screenshots/restaurant.png" alt="Restaurant" width="400"> |

| Driver dashboard |
|---|
| <img src="docs/screenshots/driver.png" alt="Driver" width="400"> |

The two map screens come from the team's SRS test runs. The ride request map is shown inside the current interface.

## Security design

- **Two-step login.** Login checks the username and password against all three account types, then emails a 6-digit one-time code. The session only starts after the code is confirmed.
- **Signed sessions.** A successful login returns a JWT that expires after 24 hours. Protected API routes check its signature through the `verifyToken` middleware (`backend/src/middleware/authMiddleware.js`).
- **Ride-start code.** Each accepted ride gets a 4-digit code that the customer reads to the driver. The driver must enter it before the trip can start, which confirms the right passenger is in the car.
- **Ownership checks.** Only the assigned driver can complete a delivery. A customer can only review orders that are their own and already delivered. Notifications can only be marked read by their recipient.
- **Server-side promo codes.** Promo codes are issued to one user and checked on the server when an order is placed.
- **Input limits.** Ratings must be 1–5 and offer discounts 0–100%.

## Tech stack

| Layer | Tools |
|---|---|
| Backend | Node.js, Express 4, Mongoose 8 (MongoDB), jsonwebtoken, cors, Nodemailer, dotenv |
| Frontend | React 19, React Router 7, Vite 7, axios, Tailwind CSS 3 + DaisyUI 4 (`forest` theme), lucide-react, react-hot-toast |
| Maps | `@react-google-maps/api` with the Maps JavaScript, Places and Directions APIs |
| Email | Gmail SMTP via Nodemailer (OTP codes, promo codes, receipts, reservation confirmations) |

## Getting started

### Prerequisites

- Node.js 18 or newer (tested with Node 22)
- MongoDB: a local server or a free MongoDB Atlas cluster
- A Gmail account with an [App Password](https://support.google.com/accounts/answer/185833), for emails
- A Google Maps API key with **Maps JavaScript API**, **Places API** and **Directions API** enabled and billing turned on. The ride screens need it.

### 1. Clone

```bash
git clone https://github.com/MahathiR27/UTHAO-Web-App.git
cd UTHAO-Web-App
```

### 2. Configure

`backend/.env`

```env
MONGO_URI=mongodb://127.0.0.1:27017/uthao
JWT_SECRET=replace-with-a-long-random-string
EMAIL_USER=your.address@gmail.com
EMAIL_PASS=your-gmail-app-password
```

`frontend/.env`

```env
VITE_MAPS_API=your-google-maps-api-key
```

| Variable | Purpose |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Key used to sign session tokens |
| `EMAIL_USER`, `EMAIL_PASS` | Gmail sender for OTP codes, promo codes, receipts and reservation emails |
| `VITE_MAPS_API` | Google Maps key for the ride request and active ride screens |

### 3. Run the backend

```bash
cd backend
npm install
npm run dev
```

The API listens on http://localhost:5001. During development every login code is also printed in this terminal, so you can test without email.

### 4. Run the frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173.

### 5. Walk through it

1. **Sign up** three accounts from the sign-up page: a customer, a restaurant and a driver.
2. As the **restaurant**, add menu items, create an offer and set a reservation limit above 0. Reservations are refused until the limit is set.
3. As the **customer**, browse restaurants, order something, confirm the cart and book a table. Then request a ride on the map.
4. As the **driver**, accept the ride, enter the customer's 4-digit code to start it, and complete it. Accept and complete the delivery as well.
5. Back as the customer, rate the driver and review the order.

## Project structure

```
backend/src/
├── server.js                     Express app and route mounting (port 5001)
├── config/db.js                  MongoDB connection
├── middleware/authMiddleware.js  JWT check on protected routes
├── controllers/                  login + OTP, users, restaurants, drivers, dashboard, rides, deliveries, notifications, email
├── routes/                       /api/signup, /api/user, /api/restaurant, /api/dashboard
└── modules/                      Mongoose schemas: users, restaurants, drivers, orders, reservations, rides, reviews, ratings, promo codes, notifications
frontend/src/
├── App.jsx                       routes
├── utils/authUtils.js            token storage and decoding
├── pages/                        one page per route
└── components/                   dashboards, ride and delivery windows, menu browser, cart, login and sign-up
```

## Team

Built at BRAC University by Md. Mahathir Alam, Syed Tahmidul Islam, Faiza Fatima Sarah and Ahmed Reaz Ashrafi.
