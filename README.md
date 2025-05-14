# Eshop-final

> Final version of the Eshop web-based shopping system  
> **Group C9 – CSCI3100, CUHK**  
> Instructor: Dr. Lam Tak Kei

---

## Overview

**Eshop** is a web-based e-commerce platform designed for online product browsing and purchasing. It provides separate interfaces and functionality for customers and administrators, with an emphasis on usability, security, modularity, and scalability. The system is suitable for learning, demonstration, and further development.

---

## Table of Contents

- [Features](#features)
- [System Architecture](#system-architecture)
- [API and Database](#api-and-database)
- [Business Workflows](#business-workflows)
- [Non-Functional Requirements](#non-functional-requirements)
- [Getting Started](#getting-started)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)

---

## Features

### Customer

- **Registration, Login, Guest Browsing**
  - Users can register, log in, or browse as guests. Guests can view products but must log in to purchase.
- **Product Browsing and Search**
  - Browse by category, search with keywords, and view product details.
- **Shopping Cart**
  - Add, modify, or remove items. Real-time price calculation.
- **Checkout and Payments**
  - Order submission and secure third-party payment (e.g., PayPal/Stripe), with order history and tracking.
- **Order History**
  - View past orders and current order status.

### Administrator

- **Product Management**
  - Add, update, or delete products. Manage inventory and receive low-stock alerts.
- **Order & User Management**
  - View, update, or cancel orders; manage user accounts and roles.
- **Audit Logs**
  - All admin actions are logged for security and traceability.

### Integrations

- **Payment Gateways:** Secure payment processing with external providers.
- **Email Notifications:** Order confirmations and status updates.
- **Shipping APIs:** Real-time delivery tracking.

---

## System Architecture

- **Frontend:** React + Vite (client/)
- **Backend:** Node.js (Express) (server/)
- **Database:** PostgreSQL or MySQL (see `online_shopping_app.sql`)
- **Communication:** RESTful JSON over HTTP/HTTPS (JWT/session-based authentication)
- **Responsive Design:** Mobile and desktop friendly

### API Endpoints (Examples)

| Function                  | Method & Endpoint            | Access         |
|---------------------------|------------------------------|---------------|
| Register                  | `POST /api/register`         | Public        |
| Login                     | `POST /api/login`            | Public        |
| Logout                    | `POST /api/logout`           | Authenticated |
| Products (list/details)   | `GET /api/products`          | Public        |
| Add Product               | `POST /api/products`         | Admin         |
| Update Product            | `PUT /api/products/:id`      | Admin         |
| Delete Product            | `DELETE /api/products/:id`   | Admin         |
| Shopping Cart             | `GET/POST/PUT/DELETE /api/cart` | Authenticated |
| Place Order               | `POST /api/orders`           | Authenticated |
| Order Tracking            | `GET /api/orders/:id`        | Authenticated |

> See the [Design and Implementation documentation](./Design%20and%20Implementation%20documentation.docx) for more detailed API and sample requests/responses.

### Database Core Tables

- `Users` (customers, admins)
- `Products`
- `Orders` & `Order_Items`
- `Cart` & `Cart_Items`
- `Category_type` & `Category_item`

> See [`online_shopping_app.sql`](./online_shopping_app.sql) for schema details.

---

## Business Workflows

1. **Customer Purchase Flow:**  
   Register/login → Browse/search → Add to cart → Checkout → Pay → Receive email → Track order

2. **Admin Product Management:**  
   Login as admin → Add/update/delete products → Manage orders and users → View audit logs

3. **Guest Browsing:**  
   Browse/search products → View details → Prompted to login to purchase

---

## Non-Functional Requirements

- **Performance:**  
  - <2s average response time, <1s for key actions
  - Supports 100–500 concurrent users
- **Security:**  
  - HTTPS, hashed passwords, role-based access, GDPR & PCI DSS compliance, data masking
- **Usability:**  
  - Responsive UI, accessible (WCAG 2.1), compatible with major browsers
- **Maintainability:**  
  - Modular codebase, clear audit logs, independent updatable modules

---

## Getting Started

### Prerequisites

- Node.js 16+
- npm
- PostgreSQL or MySQL
- HTTPS recommended for production

### Installation

1. **Clone the repository**
    ```bash
    git clone https://github.com/Harch1022/Eshop-final.git
    cd Eshop-final
    ```

2. **Initialize the database**
    ```bash
    # For PostgreSQL
    psql -U <user> -d <db> -f online_shopping_app.sql
    ```

3. **Install backend dependencies**
    ```bash
    npm install
    ```

4. **Start the backend server**
    ```bash
    node server.js
    ```

5. **Start the frontend**
    ```bash
    cd client
    npm install
    npm run dev
    ```

6. **Access the application**
    - Frontend: [http://localhost:5173](http://localhost:5173)
    - Backend API: [http://localhost:3000](http://localhost:3000)

---

## Documentation

- **Requirements:** [`GroupC9_Requirements_Specification.pdf`](./GroupC9_Requirements_Specification.pdf)
- **Design & Implementation:** [`Design and Implementation documentation.docx`](./Design%20and%20Implementation%20documentation.docx)
- **User Manual:** _To be added_

---

## Contributing

Issues and pull requests are welcome. Please see the documentation for architecture, database, and use cases before contributing.

---

## License

MIT

---

> This project is intended for educational and demonstration purposes only. For commercial use, please ensure full security and regulatory compliance.
