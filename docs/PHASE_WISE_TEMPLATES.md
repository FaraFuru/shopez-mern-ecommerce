# ShopEZ — Phase-Wise Project Templates (Week 1 – Week 5)

---

## Phase 1 (Week 1): Project Setup and Configuration

- **Objective**: Establish the MERN monorepo folder structure, initialize frontend and backend packages, and configure Git hygiene.
- **Activities Completed**:
  1. Created root workspace `Project1/` with `Client/` (React + Vite) and `Server/` (Node.js + Express).
  2. Configured `Client/` using Vite 6, React 18 (JavaScript), and Tailwind CSS v4 (`@tailwindcss/vite`), plus `react-router-dom`, `axios`, `lucide-react`, `recharts`, and `react-hot-toast`.
  3. Configured `Server/` with ES Modules (`"type": "module"`), `express`, `mongoose`, `cors`, `dotenv`, `bcryptjs`, `jsonwebtoken`, and `nodemon`.
  4. Organized MVC backend folders: `config/`, `models/`, `controllers/`, `routes/`, `middleware/`, and entrypoint `server.js`.
  5. Created `.gitignore`, `Server/.env.example`, and `Client/.env.example` to protect credentials and exclude `node_modules/`.
- **Status**: Completed & Verified.

---

## Phase 2 (Week 2): Database Development

- **Objective**: Connect MongoDB Atlas via Mongoose and design all five application schemas with proper validation and initial seed data.
- **Activities Completed**:
  1. Implemented `Server/config/db.js` to establish a reliable Mongoose connection via `MONGO_URI` (supporting both MongoDB Atlas cloud and local MongoDB).
  2. Created 5 Mongoose schemas/models in `Server/models/`:
     - `User` (`users`): `username`, unique `email`, `bcryptjs`-hashed `password`, `usertype` (`customer` / `admin`).
     - `Admin` (`admin`): dynamic hero `banner` URL and `categories` array.
     - `Product` (`products`): `title`, `description`, `mainImg`, `carousel`, `sizes`, `category`, `gender`, `price`, `discount`, `stock`, `rating`, `numReviews`, and embedded `reviews[]`.
     - `Cart` (`cart`): `userId` & `productId` references, item details, `size`, numeric `quantity`, `price`, `discount`.
     - `Order` (`orders`): `userId` & `productId` references, shipping details (`name`, `email`, `mobile`, `address`, `pincode`), `quantity`, `price`, `discount`, `finalPrice`, `paymentMethod`, `orderDate`, `deliveryDate`, and `orderStatus`.
  3. Built idempotent `Server/seed.js` seeding 3 accounts (Admin + 2 Customers), 1 storefront config (banner + 5 categories), 15 products across 5 categories (with reviews and low-stock items), and 3 sample orders.
- **Verification**: `npm run seed` executed cleanly against MongoDB Atlas (`shopez` database).
- **Status**: Completed & Verified.

---

## Phase 3 (Week 3): Backend Development

- **Objective**: Implement Express REST API endpoints, JWT authentication, role-based access control, inventory integrity, and centralized error handling.
- **Activities Completed**:
  1. Built `Server/server.js` on port `8000` with CORS, JSON body parsing, `/api/health`, and modular route mounting.
  2. Implemented `authMiddleware.js` (`protect` JWT verification and `adminOnly` RBAC guard) and `errorMiddleware.js` (`notFound` & global `errorHandler`).
  3. Implemented 5 controllers & route modules:
     - `authRoutes.js`: register, login, logout, current profile (`/me`).
     - `productRoutes.js`: public catalog with search/category/gender/sort, product details, authenticated review submission, and admin CRUD.
     - `cartRoutes.js`: authenticated cart CRUD with server-side price lookup and total quantity vs. stock validation.
     - `orderRoutes.js`: direct `buy-now`, **all-or-nothing** `place-cart-order`, user order history, user cancel (auto-restores stock), and admin order listing & status updates (auto-restores stock on cancellation).
     - `adminRoutes.js`: public storefront config, admin banner updates, user directory with order counts, and dashboard analytics aggregation (`totalRevenue`, `lowStockProducts`, `ordersByStatus`, `revenueByCategory`).
- **Verification**: 31/31 automated API integration assertions passed (including `403` RBAC check, `400` over-stock rejection, stock deduction on checkout, and stock restoration on cancel).
- **Status**: Completed & Verified.

---

## Phase 4 (Week 4): Frontend Development

- **Objective**: Build a responsive, accessible React application with clean separation between Customer Storefront (Light UI) and Admin Seller Panel (Dark UI).
- **Activities Completed**:
  1. Configured Axios API client (`services/api.js`) with automatic JWT Bearer token attachment, plus global `AuthContext` and `CartContext`.
  2. Created reusable UI components: `Navbar`, `AdminNavbar`, `Footer`, `ProductCard`, `FilterSidebar` (light & dark variants), `ProtectedRoute`, and native `<dialog>`-based `CheckoutModal` with Instant Order Confirmation.
  3. Built all Customer views: `HomePage`, `ProductsPage`, `ProductDetailPage` (with carousel & reviews), `AuthPage` (with 1-click demo autofill), `CartPage`, and `ProfilePage`.
  4. Built all Admin views: `AdminDashboardPage` (KPI cards, Recharts Bar & Pie charts, Low Stock Alerts, Live Banner Editor), `AdminUsersPage`, `AdminProductsPage`, `AdminNewProductPage`, `AdminEditProductPage`, and `AdminOrdersPage`.
- **Verification**: Production bundle built via `npm run build` with 0 errors.
- **Status**: Completed & Verified.

---

## Phase 5 (Week 5): Project Implementation, Execution & Deliverables

- **Objective**: Integrate full-stack flows, validate all 7 project objectives, prepare documentation, and package the repository for submission.
- **Activities Completed**:
  1. Verified end-to-end backend + frontend connectivity (`http://localhost:8000` & `http://localhost:5173`) and verified all 33 seeded product, category, and banner image URLs return valid HTTP 200 responses.
  2. Re-seeded MongoDB Atlas with clean demo data ready for live walkthrough and video recording.
  3. Produced submission deliverables:
     - `README.md` (setup guide, demo accounts, API reference)
     - `docs/PROJECT_DOCUMENTATION.md` (formal project report)
     - `docs/PHASE_WISE_TEMPLATES.md` (this phase-wise milestone record)
     - `docs/DEMO_VIDEO_SCRIPT.md` (4–5 minute demo video recording guide)
  4. Initialized a clean Git repository excluding `.env`, `node_modules/`, and build artifacts, ready for GitHub upload.
- **Status**: Completed & Ready for Submission.
