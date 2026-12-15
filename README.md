# 🛍️ ShopEZ

A full-stack **MERN e-commerce web application** where customers can browse, search, and buy products, while sellers manage their own shops, products, and orders from a dedicated dashboard.

Built as the **capstone project** for the **MongoDB MERN Developer program (LastMile Program) by SmartBridge Educational Services**.

[![Demo Video](https://img.shields.io/badge/Demo%20Video-YouTube-red?logo=youtube)](https://youtu.be/05tgal_BV3c?si=10wq5w4HkkjqkVsH)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-orange)

---

## 🖼️ Preview

▶️ **[Watch the demo video on YouTube](https://youtu.be/05tgal_BV3c?si=10wq5w4HkkjqkVsH)**

<!-- Add screenshots of the app here, e.g.:
![Home page](preview-1.png)

![Seller dashboard](preview-2.png)
-->

---

## 📋 Table of Contents

- [About The Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#%EF%B8%8F-tech-stack)
- [Project Structure](#-project-structure)
- [How To Run Locally](#-how-to-run-locally)
- [Author](#-author)

---

## 📖 About The Project

ShopEZ is an online marketplace that connects **customers** and **sellers** in one platform. Customers can discover products, add them to a cart or wishlist, chat with sellers, and check out. Sellers can apply for a seller account, set up their shop profile, manage products with multiple images and variants, and handle incoming orders and payment proofs.

## ✨ Features

### 🛒 For Customers
- **Product catalog** with search and filters
- **Product details page** with an image gallery (thumbnails and prev/next navigation)
- **Product variants**
- **Wishlist** and **shopping cart**
- **Checkout** with payment proof upload
- **Order history**
- **Product reviews**
- **Chat** with sellers
- **Account settings:** change email and password, upload a profile photo

### 🏪 For Sellers
- **Seller application** with ID (KTP) verification, approved by an admin
- **Shop profile** including shop location, shown on product cards
- **Product management:** add and edit products with up to 8 images
- **Seller dashboard** to manage products, orders, and payment proofs

### 🔐 Authentication & Security
- **JWT-based authentication**
- **Automatic logout** and redirect to the login page when the session token expires

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, React Router, JavaScript, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JSON Web Token (JWT) |
| Version Control | Git, GitHub |

## 📁 Project Structure

```text
ShopEz-SmartBridge/
├── Client/     # React frontend
├── Server/     # Express.js backend & MongoDB models
└── README.md
```

## 🚀 How To Run Locally

### Prerequisites
- [Node.js](https://nodejs.org/) installed
- A MongoDB database (local or MongoDB Atlas)

### 1. Clone the repository
```bash
git clone https://github.com/WinnyJazz/ShopEz-SmartBridge.git
cd ShopEz-SmartBridge
```

### 2. Set up the backend
```bash
cd Server
npm install
```

Create a `.env` file in the `Server` folder (example):

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
```

Then start the server:

```bash
npm start
```

The backend runs on `http://localhost:5000`.

### 3. Set up the frontend
Open a new terminal:

```bash
cd Client
npm install
npm start
```

> If the frontend uses Vite, run `npm run dev` instead of `npm start`.

## 👤 Author

**Jessica Winola**
Informatics Engineering, Universitas Tarumanagara
[GitHub](https://github.com/WinnyJazz) · [Portfolio](https://jessica-winola-portfolio.vercel.app/)
