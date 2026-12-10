# ShopEZ — One-Stop Shop for Online Purchases

**ShopEZ** is a full-stack MERN (MongoDB, Express.js, React.js, Node.js) e-commerce platform designed to deliver a seamless online shopping experience for customers alongside a comprehensive dark-mode seller/admin dashboard equipped with order management, inventory control, and sales analytics.

---

## Key Features

### Customer Experience
- **Dynamic Storefront (`/`)**: Admin-controlled hero banner, interactive category cards, *Recommended for You* top-rated picks, and trending products.
- **Advanced Product Discovery (`/products`)**: Live search bar, multi-category filter, gender filter, and sorting (Popular, Price Low→High, Price High→Low, Highest Discount).
- **Rich Product Details & Authentic Reviews (`/product/:id`)**: Image carousel, real-time discount pricing, live stock badges, size & quantity selectors, *Add to Cart*, *Buy Now*, and interactive customer rating & reviews.
- **Shopping Cart & Secure Checkout (`/cart`)**: Live price breakdown (Total MRP, Discount on MRP, Delivery Charges, Final Price), stock-validated quantity controls, accessible checkout dialog, server-side price calculation, and **Instant Order Confirmation**.
- **User Profile & Order Tracking (`/profile`)**: Account details, complete order history with live status badges (`order placed`, `in-transit`, `delivered`, `cancelled`), and self-service **Cancel Order** with automatic inventory restoration.

### Seller / Admin Dashboard
- **Analytics & KPI Dashboard (`/admin`)**: Real-time metrics (`Total Users`, `All Products`, `All Orders`, `Total Revenue`), interactive **Recharts** visualizations (Revenue by Category & Order Status Distribution), **Low Stock Inventory Alerts** (`< 10` units), and live **Storefront Banner** editor.
- **User Management (`/admin/users`)**: View all registered accounts, roles, order counts, and signup dates.
- **Catalog & Inventory Management (`/admin/products`, `/admin/new-product`, `/admin/update-product/:id`)**: Filterable catalog, full CRUD operations, multi-image carousel URLs, size options, custom categories, and stock management.
- **Order Fulfillment (`/admin/orders`)**: View all customer orders with full shipping details and update statuses (`order placed` → `in-transit` → `delivered` / `cancelled`) with automatic stock rollback on cancellation.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18 (Vite), React Router v6, Tailwind CSS v4 (`@tailwindcss/vite`), Axios, Lucide React, Recharts, React Hot Toast |
| **Backend** | Node.js (ES Modules), Express.js, Mongoose, JSON Web Token (`jsonwebtoken`), `bcryptjs`, `cors`, `dotenv` |
| **Database** | MongoDB (Atlas Cloud or Local MongoDB Community Server) — 5 Collections (`users`, `admin`, `products`, `cart`, `orders`) |

---

## Project Structure

```text
Project1/
├── Client/                     # React + Vite Frontend
│   ├── src/
│   │   ├── components/         # Navbar, AdminNavbar, Footer, ProductCard, FilterSidebar, CheckoutModal, ProtectedRoute
│   │   ├── context/            # AuthContext, CartContext
│   │   ├── pages/
│   │   │   ├── AuthPage.jsx
│   │   │   ├── customer/       # HomePage, ProductsPage, ProductDetailPage, CartPage, ProfilePage
│   │   │   └── admin/          # AdminDashboardPage, AdminUsersPage, AdminProductsPage, AdminNewProductPage, AdminEditProductPage, AdminOrdersPage
│   │   ├── services/           # api.js (Axios + JWT interceptor)
│   │   └── utils/              # format.js (currency, discount, image fallback)
│   ├── .env.example
│   └── vite.config.js
├── Server/                     # Express + Mongoose MVC Backend
│   ├── config/db.js
│   ├── controllers/            # auth, product, cart, order, admin controllers
│   ├── middleware/             # authMiddleware (JWT + adminOnly), errorMiddleware
│   ├── models/                 # User, Admin, Product, Cart, Order schemas
│   ├── routes/                 # auth, product, cart, order, admin routes
│   ├── seed.js                 # Idempotent database seeder
│   ├── server.js               # Express server entrypoint (Port 8000)
│   └── .env.example
├── docs/
│   ├── PROJECT_DOCUMENTATION.md
│   ├── PHASE_WISE_TEMPLATES.md
│   └── DEMO_VIDEO_SCRIPT.md
└── README.md
```

---

## Getting Started (Local Setup)

### Prerequisites
- **Node.js** v18+ and **npm** v9+
- **MongoDB** (MongoDB Atlas free cluster or local MongoDB Community Server)

### 1. Clone & Configure Environment
```bash
git clone <your-repo-url>
cd Project1
```

Create `Server/.env` by copying `Server/.env.example`:
```env
PORT=8000
MONGO_URI=mongodb://127.0.0.1:27017/shopez
# Or use MongoDB Atlas:
# MONGO_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/shopez?retryWrites=true&w=majority
JWT_SECRET=replace_with_a_strong_secret_key
CLIENT_URL=http://localhost:5173
```

*(Optional)* Create `Client/.env` from `Client/.env.example`:
```env
VITE_API_URL=http://localhost:8000/api
```

### 2. Install Dependencies & Seed Database
```bash
# Backend
cd Server
npm install
npm run seed

# Frontend (in a new terminal)
cd ../Client
npm install
```

### 3. Run the Application
```bash
# Terminal 1 — Start Backend (http://localhost:8000)
cd Server
npm run dev

# Terminal 2 — Start Frontend (http://localhost:5173)
cd Client
npm run dev
```

Open **http://localhost:5173** in your browser.

---

## Demo Accounts (Pre-Seeded)

| Role | Email | Password |
| :--- | :--- | :--- |
| **Customer** | `customer@shopez.com` | `customer123` |
| **Admin / Seller** | `admin@shopez.com` | `admin123` |
| **Customer 2** | `sarah@shopez.com` | `password123` |

*(The Login page also includes 1-click **Customer Demo** and **Admin Demo** autofill buttons for quick testing.)*

---

## REST API Endpoints Summary

| Module | Method & Route | Access | Description |
| :--- | :--- | :--- | :--- |
| **Health** | `GET /api/health` | Public | API server status check |
| **Auth** | `POST /api/auth/register` | Public | Register user (returns JWT) |
| **Auth** | `POST /api/auth/login` | Public | Authenticate user (returns JWT) |
| **Auth** | `POST /api/auth/logout` | Private | Logout confirmation |
| **Auth** | `GET /api/auth/me` | Private | Get active user profile |
| **Products** | `GET /api/products` | Public | List products (`?search=&category=&gender=&sort=`) |
| **Products** | `GET /api/products/:id` | Public | Get single product with reviews |
| **Products** | `POST /api/products/:id/reviews` | Private | Add/update product rating & review |
| **Products** | `POST /api/products` | Admin | Create new product |
| **Products** | `PUT /api/products/:id` | Admin | Update product details & stock |
| **Products** | `DELETE /api/products/:id` | Admin | Delete product |
| **Cart** | `GET /api/cart` | Private | Get user's cart items |
| **Cart** | `POST /api/cart` | Private | Add item to cart (stock validated) |
| **Cart** | `PUT /api/cart/:id` | Private | Update item quantity (stock validated) |
| **Cart** | `DELETE /api/cart/:id` | Private | Remove item from cart |
| **Orders** | `POST /api/orders/buy-now` | Private | Direct single-item checkout (deducts stock) |
| **Orders** | `POST /api/orders/place-cart-order` | Private | All-or-nothing cart checkout (deducts stock & clears cart) |
| **Orders** | `GET /api/orders/my-orders` | Private | Get user's order history |
| **Orders** | `PUT /api/orders/:id/cancel` | Private | Cancel own order (restores stock) |
| **Orders** | `GET /api/orders` | Admin | List all platform orders |
| **Orders** | `PUT /api/orders/:id/status` | Admin | Update order status (restores stock if cancelled) |
| **Admin** | `GET /api/admin/config` | Public | Get storefront banner & categories |
| **Admin** | `PUT /api/admin/banner` | Admin | Update hero banner URL |
| **Admin** | `GET /api/admin/users` | Admin | List all users with order counts |
| **Admin** | `GET /api/admin/analytics` | Admin | KPI summary, low stock alerts & chart metrics |

---

## Documentation & Deliverables

Additional project deliverables are located in the [`docs/`](./docs/) directory:
- [`docs/PROJECT_DOCUMENTATION.md`](./docs/PROJECT_DOCUMENTATION.md) — Complete formal project report
- [`docs/PHASE_WISE_TEMPLATES.md`](./docs/PHASE_WISE_TEMPLATES.md) — Week 1 to Week 5 milestone templates
- [`docs/DEMO_VIDEO_SCRIPT.md`](./docs/DEMO_VIDEO_SCRIPT.md) — Step-by-step demonstration video script
