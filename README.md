# 🍔 MERN Food Ordering Website

## 📌 Project Description

This is a full-stack **Food Ordering Web Application** built using the **MERN Stack** (MongoDB, Express.js, React.js, Node.js).
Users can browse food items, add them to cart, and place orders online easily.

---

## 🚀 Features

* 🔐 User Authentication (Signup / Login)
* 🍕 Browse Food Menu
* 🔎 Search & Filter Food Items
* 🛒 Add to Cart / Remove Items
* 💳 Checkout & Order Placement
* 📦 Order History Tracking
* 🛠️ Admin Panel (Manage Food Items & Orders)
* 📱 Fully Responsive UI

---

## 🏗️ Tech Stack

### Frontend

* React.js
* CSS / Bootstrap / Tailwind CSS

### Backend

* Node.js
* Express.js

### Database

* MongoDB

---

## 📂 Project Structure

```id="w1j2k3"
food-ordering-app/
│
├── client/        # React frontend
├── server/        # Backend (Node + Express)
├── models/        # MongoDB schemas
├── routes/        # API routes
├── controllers/   # Logic
├── config/        # DB connection
└── .env           # Environment variables
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```id="q2w3e4"
git clone https://github.com/your-username/food-ordering-app.git
cd food-ordering-app
```

### 2️⃣ Install Dependencies

#### Backend

```id="a1s2d3"
cd server
npm install
```

#### Frontend

```id="z9x8c7"
cd client
npm install
```

---

## 🔑 Environment Variables

Create a `.env` file in **server folder** and add:

```id="env001"
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

---

## ▶️ Run the Application

### Start Backend

```id="run001"
cd server
npm start
```

### Start Frontend

```id="run002"
cd client
npm start
```

---

## 🌐 API Endpoints (Sample)

* `POST /api/auth/register` → Register user
* `POST /api/auth/login` → Login user
* `GET /api/foods` → Get all food items
* `POST /api/cart` → Add to cart
* `POST /api/orders` → Place order

---

## 📸 Screenshots

(Add screenshots of Home, Menu, Cart, Checkout pages)

---

## 🤝 Contributing

Feel free to fork this repository and contribute.

---

## 📄 License

MIT License

---

## 👨‍💻 Author

**Saikam Johnson**

---
