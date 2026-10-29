# full-stack-Zerodha-inspired-deployed-application
# Frontend Link: https://frontend-21-vjdh.onrender.com
# Dashboard Link: https://dashboard-2-qpiu.onrender.com
# Backend Link:  https://backend-20-lfau.onrender.com


# Zerodha Clone — Full-Stack Trading Platform 📈

A production-ready, full-stack stock trading and investment platform inspired by Zerodha Kite. The application features user portfolio tracking, real-time holdings and positions management, interactive charting, buy/sell order execution, and an administrative dashboard.

---

## 🚀 Live Demo & Deployment

* **Trading Client (Dashboard):** [Live App URL](https://www.google.com/search?q=https://your-trading-client.onrender.com) *(Update with your active deployment link)*
* **Admin Dashboard:** [Live Admin URL](https://www.google.com/search?q=https://your-admin-dashboard.onrender.com) *(Update with your active deployment link)*
* **Backend API:** [API Endpoint](https://your-backend-api.onrender.com)

---

## ✨ Features

* **Authentication & Security:** Secure user registration and login using JWT (JSON Web Tokens) with hashed credentials via bcrypt.
* **Holdings & Positions:** Live tracking of stock investments, average prices, net quantity, profit/loss (P&L), and day percentage changes.
* **Order Execution:** Place market/limit buy and sell orders with immediate portfolio and fund updates.
* **Admin Dashboard:** Overview of total trading volume, active users, open orders, and market liquidity analytics.
* **Interactive Visualizations:** Historical performance charts and allocation breakdowns built with Chart.js.
* **RESTful API Architecture:** Decoupled backend handling order matching logic, user sessions, and portfolio computations.
* **Responsive UI:** Modern, clean trading interface inspired by Zerodha's minimalist Kite web portal.

---

## 🛠️ Tech Stack

* **Frontend:** React.js, React Router, HTML5, CSS3, Chart.js
* **Backend:** Node.js, Express.js
* **Database:** MongoDB, Mongoose ODM
* **Authentication:** JSON Web Tokens (JWT), bcryptjs
* **State & HTTP:** Axios, React Context API
* **Deployment:** Render / Cloud hosting

---

## 📁 Repository Structure

```text
full-stack-Zerodha-inspired-deployed-application/
├── backend/                  # Express REST API
│   ├── controllers/          # Business logic for orders, holdings, users
│   ├── models/               # Mongoose schemas (Holdings, Orders, Positions, User)
│   ├── routes/               # Express endpoints (/api/v1/...)
│   ├── middleware/           # JWT auth and error handling
│   ├── index.js              # Server entry point
│   └── package.json
│
├── frontend/                 # Core user trading interface
│   ├── public/
│   ├── src/
│   │   ├── components/       # Watchlist, Holdings, Positions, Buy/Sell modals
│   │   ├── pages/            # Home, Dashboard, Orders, Analytics
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
│
├── dashboard/                # Admin analytics portal (if separate client)
│   ├── src/
│   └── package.json
│
└── README.md

```

---

## ⚙️ Local Setup & Installation

### 1. Prerequisites

* [Node.js](https://nodejs.org/) (v16.x or higher)
* [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
* [MongoDB](https://www.mongodb.com/) (Local instance or MongoDB Atlas URI)

### 2. Clone the Repository

```bash
git clone https://github.com/shifa455/full-stack-Zerodha-inspired-deployed-application.git
cd full-stack-Zerodha-inspired-deployed-application

```

### 3. Backend Setup

```bash
cd backend
npm install

```

Create a `.env` file in the `backend/` directory:

```env
PORT=3002
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLIENT_URL=http://localhost:3000

```

Start the backend server:

```bash
# Production
npm start

# Development (with auto-reload)
npx nodemon index.js

```

### 4. Frontend Setup

In a new terminal window:

```bash
cd frontend
npm install

```

Create a `.env` file in the `frontend/` directory:

```env
REACT_APP_API_URL=http://localhost:3002/api

```

Start the React development server:

```bash
npm start

```

The application will be accessible at `http://localhost:3000`.

---

## 📡 API Overview

| Method | Endpoint | Description | Access |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Register a new user | Public |
| `POST` | `/api/auth/login` | Authenticate and return JWT token | Public |
| `GET` | `/api/allHoldings` | Retrieve user's current stock holdings | Private |
| `GET` | `/api/allPositions` | Retrieve user's open day positions | Private |
| `POST` | `/api/newOrder` | Submit a buy or sell trade order | Private |
| `GET` | `/api/orders` | Retrieve order history | Private |

---

## 👩‍💻 Author

* GitHub: [@shifa455](https://github.com/shifa455)
