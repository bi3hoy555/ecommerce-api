# 🛒 E-Commerce REST API

A production-ready e-commerce backend built with **Node.js**, **Express**, and **MongoDB**.

## ✨ Features

- 🔐 JWT Authentication & Role-based Access (Admin / User)
- 🛍️ Product Management with search, filters & pagination
- 📁 Category System with nested sub-categories
- 🛒 Shopping Cart with auto total calculation
- 📦 Order Management with full lifecycle tracking
- ⭐ Product Reviews & Ratings System
- ❤️ Wishlist functionality
- 📊 Stock management with automatic updates

## 🛠 Tech Stack

| Layer      | Technology                  |
|------------|-----------------------------|
| Runtime    | Node.js                     |
| Framework  | Express.js                  |
| Database   | MongoDB + Mongoose           |
| Auth       | JWT + bcryptjs              |
| Slugs      | slugify                     |

## 🚀 Getting Started

```bash
git clone https://github.com/bi3hoy555/ecommerce-api
cd ecommerce-api
npm install
cp .env.example .env
npm run dev
```

## 📡 API Endpoints

### Auth
| Method | Endpoint           | Access  |
|--------|--------------------|---------|
| POST   | /api/auth/register | Public  |
| POST   | /api/auth/login    | Public  |
| GET    | /api/auth/me       | Private |
| PUT    | /api/auth/me       | Private |

### Products
| Method | Endpoint                    | Access  |
|--------|-----------------------------|---------|
| GET    | /api/products               | Public  |
| GET    | /api/products/:id           | Public  |
| POST   | /api/products               | Admin   |
| PUT    | /api/products/:id           | Admin   |
| DELETE | /api/products/:id           | Admin   |
| POST   | /api/products/:id/review    | Private |
| POST   | /api/products/:id/wishlist  | Private |

### Cart
| Method | Endpoint          | Access  |
|--------|-------------------|---------|
| GET    | /api/cart         | Private |
| POST   | /api/cart         | Private |
| PUT    | /api/cart/:id     | Private |
| DELETE | /api/cart         | Private |

### Orders
| Method | Endpoint                 | Access  |
|--------|--------------------------|---------|
| POST   | /api/orders              | Private |
| GET    | /api/orders/my           | Private |
| GET    | /api/orders/:id          | Private |
| DELETE | /api/orders/:id/cancel   | Private |
| GET    | /api/orders              | Admin   |
| PUT    | /api/orders/:id/status   | Admin   |

## 🔍 Product Query Params

```
?search=phone         Search by name/description
?category=<id>        Filter by category
?brand=samsung        Filter by brand
?minPrice=100         Minimum price
?maxPrice=500         Maximum price
?featured=true        Featured products only
?page=1&limit=12      Pagination
?sort=-price          Sort (- for descending)
```

## 👤 Author

**Bishoy Ibrahim** — [github.com/bi3hoy555](https://github.com/bi3hoy555)
