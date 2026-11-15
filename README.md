# 🍽️ Maison — Restaurant Management System

<p align="center">
  <a href="https://restaurant-management-system-duet.vercel.app/">
    <img src="https://img.shields.io/badge/🌐_LIVE_PREVIEW-Visit_Maison-572b35?style=for-the-badge" alt="Live Preview" />
  </a>
  <a href="https://github.com/imama-ansari14/restaurant-management-system-DUET">
    <img src="https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github" alt="GitHub Repository" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15-black?style=flat-square&logo=next.js" />
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" />
  <img src="https://img.shields.io/badge/C++-17-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Crow-Backend-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/Deployment-Vercel-black?style=flat-square&logo=vercel" />
</p>

<p align="center">
  A modern, web-based restaurant management system with a Next.js frontend and a C++ backend.
</p>

---

## 📖 Overview

Maison is a web-based Restaurant Management System built with **Next.js, Tailwind CSS, C++ and Crow**. It allows customers to explore the menu, search dishes, place orders, calculate bills, and generate receipts.

The project demonstrates frontend development, backend API integration, and core programming concepts through a practical restaurant application.

## ✨ Features

- **Dynamic Menu** — Browse restaurant dishes with descriptions and prices.
- **Category Filtering** — Filter menu items by food category.
- **Live Search** — Quickly find specific dishes.
- **Shopping Cart** — Add, remove, and update item quantities.
- **Order Processing** — Submit customer orders to the C++ backend.
- **Bill Calculation** — Calculate subtotal, 5% tax, and final total on the backend.
- **Receipt Generation** — Generate and print order receipts.
- **Responsive UI** — Modern interface for desktop and mobile screens.

## 🛠️ Tech Stack

| Technology   | Purpose                        |
| ------------ | ------------------------------ |
| Next.js      | Frontend framework             |
| React        | UI components                  |
| Tailwind CSS | Styling and responsive design  |
| TypeScript   | Frontend programming           |
| C++17        | Backend logic                  |
| Crow         | C++ web framework and REST API |
| CMake        | Backend build system           |
| Vercel       | Frontend deployment            |
| Docker       | Backend containerization       |

## 🏗️ Project Architecture

```text
Maison/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── main.cpp
│   ├── CMakeLists.txt
│   └── Dockerfile
│
├── .github/
├── .gitignore
└── README.md
```

## 🔌 Backend API

The C++ backend exposes REST API endpoints for menu management and order processing.

| Method | Endpoint                           | Description                  |
| ------ | ---------------------------------- | ---------------------------- |
| GET    | `/api/health`                      | Check backend status         |
| GET    | `/api/menu`                        | Retrieve menu items          |
| GET    | `/api/menu?search=burger`          | Search menu items            |
| GET    | `/api/menu?category=Main%20Course` | Filter by category           |
| POST   | `/api/orders`                      | Submit a customer order      |
| GET    | `/api/receipts/:id`                | Retrieve a generated receipt |


## 🚀 Deployment

- **Frontend:** Deployed using Vercel.
- **Backend:** Built as a Docker container on Snapdeploy.
- **API Connection:** The frontend uses `NEXT_PUBLIC_API_URL` to communicate with the deployed backend.

## ⚠️ Project Limitations

- Orders and receipts are stored in memory, not in a permanent database.
- No user authentication or role management.
- No online payment integration.
- Data may be lost when the backend restarts.

## 🔮 Future Improvements

- Database integration for persistent storage.
- Admin dashboard for menu and order management.
- User authentication and authorization.
- Online payment integration.
- Order status tracking.
- Inventory management.

## 👥 Team

Developed as a **Programming Fundamentals Group Project** at Dawood University of Engineering and Technology (DUET).

## 📌 Project Links

- 🌐 [Live Website](https://restaurant-management-system-duet.vercel.app/)
- 💻 [GitHub Repository](https://github.com/imama-ansari14/restaurant-management-system-DUET)

---

<p align="center">
  Made with ❤️ by the Maison Development Team
</p>
