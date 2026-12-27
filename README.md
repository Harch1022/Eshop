# Eshop — Full-Stack E-Commerce Web Application

A full-stack e-commerce web application built with **React 19**, **Ant Design 5**, **Express 5**, and **MySQL**. It provides separate customer and administrator portals, covering product browsing, search, category filtering, shopping cart management, order placement, image upload, and full catalog/order administration.

---

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Frontend** | React 19, Vite 6, React Router v7, Ant Design 5, Axios |
| **Backend** | Node.js, Express 5, Multer (in-memory image upload), CORS |
| **Database** | MySQL 8 (`mysql2`), relational schema with cascading foreign keys |

---

## Features

### Customer Portal
- **Authentication**: User registration, login, and session persistence via `sessionStorage` with role-based route guards.
- **Product Discovery**: Browse the catalog, filter by category, search by product name, and inspect product detail pages with images stored in MySQL (`LONGBLOB`) and served as Base64 data URLs.
- **Shopping Cart**: Add items, adjust quantities (with per-item purchase cap), remove items, and review real-time totals.
- **Order Placement & History**: Submit orders with line items and view personal order history.

### Admin Dashboard
- **Product Management**: Create, update, and delete products, including product image uploads (up to 5 MB via `multer`).
- **Category Management**: Create, rename, and delete product categories with cascading cleanup.
- **Order Management**: View joined customer/product order records across all users and delete orders.

---

## Project Structure

```text
Eshop-final/
├── client/                  # React + Vite frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── AdminPage/   # Product, Category, and Order management tables & forms
│   │   │   ├── AuthPage/    # Login and registration views
│   │   │   ├── CartPage/    # Shopping cart and checkout
│   │   │   ├── OrdersPage/  # Customer order history
│   │   │   ├── ProductPage/ # Catalog listing, search, and category filtering
│   │   │   └── ProductInfoPage/
│   │   ├── App.jsx          # Route definitions and cart/session state
│   │   └── main.jsx
│   ├── eslint.config.js
│   ├── package.json
│   └── vite.config.js
├── server/                  # Express REST API backend
│   ├── server.js            # Express app & REST endpoints (port 3001)
│   ├── connect.js           # MySQL connection configured via environment variables
│   ├── init.js              # Schema initialization on startup
│   ├── get.js               # Read queries (including multi-table order joins)
│   ├── insert.js            # Insert queries
│   ├── update.js            # Update queries
│   ├── delete.js            # Delete queries
│   └── package.json
├── database/
│   └── online_shopping_app.sql  # MySQL schema and sample seed data
├── .env.example
├── .gitattributes
└── LICENSE
```

---

## Database Schema

The backend automatically initializes tables if they do not exist (`server/init.js`), and a full schema + sample dataset dump is provided in [`database/online_shopping_app.sql`](./database/online_shopping_app.sql).

- `Users` — user accounts (`UserID`, `Name`, `Email`, `Password`, `Role`, `RegistrationDate`)
- `Products` — catalog items with `LONGBLOB` images (`ProductID`, `ProductName`, `ProductStock`, `ProductDescription`, `ProductPrice`, `ProductImage`)
- `Orders` — customer order headers (`OrderID`, `UserID`, `OrderDate`)
- `Order_Items` — order line items with quantity check constraint (`OrderID`, `ProductID`, `Number`)
- `Category_type` — product categories (`TypeID`, `TypeName`)
- `Category_item` — many-to-many product-to-category mapping (`ProductID`, `TypeID`)

---

## REST API Overview

Base URL: `http://localhost:3001`

| Resource | Endpoints |
|----------|-----------|
| **Users** | `GET /api/users`, `GET /api/users/login`, `POST /api/users`, `PUT /api/users/update`, `DELETE /api/users/:id`, `DELETE /api/users/byCredentials` |
| **Products** | `GET /api/products` (`?productId=` / `?name=`), `POST /api/products` (multipart image), `PUT /api/products/update`, `DELETE /api/products/:id` |
| **Categories** | `GET /api/category-types`, `POST /api/category-type`, `PUT /api/category/update`, `DELETE /api/category-types/:id`, `GET /api/category-items`, `POST /api/category-item` |
| **Orders** | `GET /api/orders` (`?userId=`), `POST /api/orders`, `DELETE /api/orders/:id`, `GET /api/order-items`, `POST /api/order-items` |

---

## Getting Started

### Prerequisites

- **Node.js** 18+ and **npm**
- **MySQL** 8.0+

### 1. Clone the repository

```bash
git clone https://github.com/Harch1022/Eshop-final.git
cd Eshop-final
```

### 2. Initialize the MySQL database

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS online_shopping_app;"
mysql -u root -p online_shopping_app < database/online_shopping_app.sql
```

### 3. Configure environment variables & start the backend

```bash
cp .env.example server/.env
# Edit server/.env with your MySQL credentials

cd server
npm install
node --env-file=.env server.js
```

> If using Node.js < 20.6, export the variables (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `PORT`) in your shell and run `npm start`.

The backend API runs on `http://localhost:3001`.

### 4. Start the frontend

```bash
cd client
npm install
npm run dev
```

The frontend dev server runs on `http://localhost:5173`.

---

## License

This project is licensed under the [MIT License](./LICENSE).
