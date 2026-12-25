# 🍔 Food Delivery Platform (Full-Stack MERN)

A production-ready, full-stack food delivery web application built with the **MERN stack** (MongoDB, Express.js, React 19, Node.js). Designed with a clean modular architecture, secure JWT cookie-based authentication, cloud media management via ImageKit, and a dedicated admin dashboard for managing menus, categories, orders, and customer messages.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20App-f97316?style=for-the-badge)]( https://foodexpress-f315.onrender.com)
[![GitHub](https://img.shields.io/badge/GitHub-Repo-181717?style=for-the-badge&logo=github)](https://github.com/faria-rashid-ananna65/Food-Delivery-Web-App)
[![Stack](https://img.shields.io/badge/Stack-MERN-339933?style=for-the-badge&logo=mongodb&logoColor=white)](#tech-stack)

## Demo Accounts

### Admin Account
- **Email:** `admin1@gmail.com.com`
- **Password:** `admin123`

### Regular User Account
- **Email:** `demo1@gmail.com`
- **Password:** `demo123`

Website Screenshots
![Homepage Screenshot](./screenshot/home.png)
![Menu](./screenshot/menu.png)
![Cart](./screenshot/cart.png)
![Order place](./screenshot/order_place.png)
![Admin Dashboard](./screenshot/admin.png)
![Admin menu_add page](./screenshot/menu_add.png)
![Admin order page ](./screenshot/admin_order.png)
---

## ✨ Key Features

- **Authentication & Security:** Secure user registration and login powered by **JWT stored in HTTP-only cookies**, password hashing with **bcryptjs**, and CORS configured with credentials.
- **Dynamic Menu & Categories:** Browse food items organized by categories with responsive layouts, smooth **GSAP** animations, and crisp **Lucide** icons.
- **Shopping Cart & Order Management:** Add, update, and remove cart items seamlessly with persistent backend API syncing and end-to-end order placement.
- **Cloud Media Uploads:** Image uploads handled via **Multer** and stored/optimized on **ImageKit**.
- **Admin Dashboard:** Dedicated `/api/admin` management routes to oversee categories, menus, incoming orders, and customer messages.
- **Customer Messaging:** Built-in contact/messaging flow connected to `/api/messages`.
- **Production-Ready Single-Server Deployment:** Express serves the compiled Vite production bundle (`frontend/dist`) directly, configured for one-click deployment on **Render** (`render.yaml`).

---

## 🛠️ Tech Stack

### Frontend
- **React 19** & **Vite 6** — Fast development and optimized production builds
- **React Router DOM v7** — Client-side routing
- **Tailwind CSS v3** — Utility-first responsive styling with custom brand palette
- **Axios** — API communication with centralized client configuration
- **React Hook Form** — Performant form handling and validation
- **React Hot Toast** — Clean toast notifications for user feedback
- **GSAP** & **Lucide React** — Smooth UI animations and modern iconography

### Backend
- **Node.js (ES Modules)** & **Express.js v4** — RESTful API server
- **MongoDB** & **Mongoose v8** — NoSQL database and schema modeling
- **JSON Web Tokens (JWT)** & **cookie-parser** — Stateless auth via HTTP-only cookies
- **bcryptjs** — Secure password hashing
- **ImageKit** & **Multer** — Image upload processing and cloud CDN delivery
- **dotenv** & **CORS** — Environment configuration and cross-origin security

---

## 📁 Project Architecture

```text
food-delivery/
├── backend/
│   ├── src/
│   │   ├── config/          # Database & external service configuration (db.js)
│   │   ├── controllers/     # Request handlers & business logic
│   │   ├── middleware/      # Auth & centralized errorHandler.js
│   │   ├── models/          # Mongoose schemas & models
│   │   ├── routes/          # Express route definitions
│   │   ├── services/        # Reusable service logic
│   │   ├── utils/           # Helper utilities
│   │   └── app.js           # Express app setup, middleware & API routes
│   ├── server.js            # Entry point (DB connection + static dist serving)
│   ├── package.json
│   └── .env.example
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/             # Axios API layer
│   │   ├── components/      # Reusable UI components
│   │   ├── context/         # React Context for global state
│   │   ├── pages/           # Application pages/views
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── tailwind.config.js
│   ├── vite.config.js
│   ├── package.json
│   └── .env.example
└── render.yaml              # Render deployment configuration

```
**Environment Variables**

**backend/.env**
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLIENT_URL=http://localhost:5173
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint


```

### Run the Application

## Backend (dev mode):

```bash
cd backend
npm install
npm run dev
```
## Frontend:

```bash
cd frontend
npm install
npm run dev
```

## 🔌 API Endpoints

All API routes are prefixed with `/api`.

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| **AUTH** | | | |
| `POST` | `/api/auth/register` | Public | Register a new user account |
| `POST` | `/api/auth/login` | Public | Login & set HTTP-only JWT cookie |
| `POST` | `/api/auth/logout` | Private | Clear auth cookie & logout |
| `GET` | `/api/auth/me` | Private | Get currently logged-in user |
| **CATEGORIES & MENU** | | | |
| `GET` | `/api/categories` | Public | Fetch all food categories |
| `GET` | `/api/menus` | Public | Fetch all menu items |
| `GET` | `/api/menus/:id` | Public | Get details of a single menu item |
| **CART** | | | |
| `GET` | `/api/cart` | Private | Get current user's cart items |
| `POST` | `/api/cart` | Private | Add an item to the cart |
| `PUT` | `/api/cart/:itemId` | Private | Update item quantity in cart |
| `DELETE` | `/api/cart/:itemId` | Private | Remove an item from cart |
| **ORDERS** | | | |
| `POST` | `/api/orders` | Private | Place a new food order |
| `GET` | `/api/orders/my-orders` | Private | Get logged-in user's order history |
| **MESSAGES** | | | |
| `POST` | `/api/messages` | Public | Send a contact/support message |
| **ADMIN** | | | |
| `GET` | `/api/admin/stats` | Admin | Dashboard overview & analytics |
| `POST` | `/api/categories` | Admin | Create a new category |
| `POST` | `/api/menus` | Admin | Add a new menu item (with ImageKit) |
| `GET` | `/api/orders` | Admin | View all customer orders |
| `PUT` | `/api/orders/:id/status` | Admin | Update order delivery status |


### Author

**Faria Rashid Ananna (Faria WebDev)**
**GitHub: (https://github.com/faria-rashid-ananna65)**
**LinkedIn: (https://www.linkedin.com/in/faria-rashid-ananna-a06839335)**


### Phase 1 - Mobile (Future)
- [ ] React Native mobile app
- [ ] Offline mode with sync
- [ ] Camera integration for task attachments
- [ ] Biometric login

---

## License

MIT
