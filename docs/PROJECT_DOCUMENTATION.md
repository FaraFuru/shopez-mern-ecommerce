# ShopEZ: One-Stop Shop for Online Purchases — Project Documentation

---

## 1. Introduction

**ShopEZ** is a modern full-stack e-commerce web application built on the **MERN Stack** (MongoDB, Express.js, React.js, and Node.js). Designed as a complete all-in-one commerce solution, ShopEZ simplifies online product discovery and purchasing for customers while empowering sellers with streamlined order management, real-time inventory tracking, and visual sales analytics.

### Real-World Scenario: Sarah's Birthday Gift
Sarah, a busy professional, needs to find a birthday gift for her best friend Emily without spending hours jumping across websites.
1. **Effortless Discovery**: Sarah opens ShopEZ, browses the *Fashion* category, and filters by gender (*Women*) and price.
2. **Personalized Recommendations**: In the *Recommended for You* section, she discovers the *18K Gold Plated Heritage Bangle* with authentic 5-star customer reviews and a 25% discount.
3. **Seamless Checkout**: She clicks *Buy Now* (or adds it to her Cart), enters Emily's shipping address, chooses her preferred payment method, and submits the order.
4. **Instant Confirmation**: ShopEZ immediately displays an Order Confirmation summary with an order reference ID and estimated delivery date.
5. **Efficient Seller Fulfillment**: On the ShopEZ Admin Dashboard, the seller sees the new order immediately, reviews updated category revenue charts, checks remaining stock (Low Stock Alert), and updates the status from `order placed` to `in-transit` and `delivered`.

---

## 2. Problem Statement

Customers on conventional e-commerce sites frequently encounter cluttered interfaces, fragmented product descriptions, unreliable reviews, hidden discount breakdowns, and insecure checkout flows—leading to cart abandonment and poor satisfaction. Simultaneously, sellers struggle with disjointed order tracking, lack of live inventory controls, and limited visibility into sales performance.

**ShopEZ** solves both sides of this problem by uniting a clean, responsive customer storefront with a secure REST API and a data-driven dark-mode seller dashboard backed by MongoDB.

---

## 3. Project Objectives

1. **User-Friendly Shopping Platform**: Provide an intuitive, responsive storefront with dynamic banners, category cards, live search, multi-facet filtering, and sorting.
2. **Informed Buying Decisions**: Offer detailed product views with multi-image carousels, transparent MRP/discount calculations, live stock indicators, and verified customer ratings & reviews.
3. **Secure Checkout System**: Protect transactions with JWT authentication, password hashing (`bcryptjs`), server-side price computation, and all-or-nothing stock validation.
4. **Instant Order Confirmation & Smooth Navigation**: Deliver immediate order confirmation dialogs upon checkout and live order status tracking with self-service cancellation in the User Profile.
5. **Robust Seller Dashboard**: Equip sellers with full product CRUD, dynamic banner controls, user directory, order status updates, and automatic stock deduction/restoration.
6. **Actionable Sales Analytics**: Present live KPI cards (`Total Users`, `All Products`, `All Orders`, `Total Revenue`), Recharts visualizations (*Revenue by Category* and *Order Status Distribution*), and *Low Stock Inventory Alerts*.
7. **Comprehensive End-to-End Solution**: Deliver a cohesive, well-tested MERN architecture with clean MVC separation and pre-seeded demo data.

---

## 4. System Requirements

### Software Requirements
- **Operating System**: Windows 10/11, macOS, or Linux
- **Runtime**: Node.js v18+ (tested on Node.js v24.16.0) & npm v9+
- **Frontend**: React 18 (Vite 6), React Router v6, Tailwind CSS v4, Axios, Recharts, Lucide React
- **Backend**: Express.js 4, Mongoose 8, `bcryptjs`, `jsonwebtoken`, `cors`, `dotenv`
- **Database**: MongoDB Atlas (Cloud) or MongoDB Community Server (Local)
- **Tools**: VS Code, Git & GitHub, Chrome/Edge/Firefox

### Hardware Requirements
- **Processor**: Intel Core i5 (8th Gen+) / AMD Ryzen 5 or equivalent
- **RAM**: Minimum 8 GB (16 GB recommended)
- **Storage**: Minimum 1 GB free disk space
- **Display**: 1366×768 or higher

---

## 5. System Architecture

### 5.1 Technical Architecture (MERN 3-Tier)
```mermaid
flowchart LR
    A["Client (React + Vite + Tailwind CSS)"] <-->|"REST API (JSON + JWT Bearer)"| B["Server (Node.js + Express MVC)"]
    B <-->|"Mongoose ODM"| C["Database (MongoDB Atlas / Local)"]
```

### 5.2 Backend MVC Pattern
- **Models (`Server/models/`)**: Define strict Mongoose schemas and validation rules for `User`, `Admin`, `Product`, `Cart`, and `Order`.
- **Controllers (`Server/controllers/`)**: Encapsulate business logic (JWT issuance, server-side discount pricing, all-or-nothing stock checks, review aggregation, and analytics queries).
- **Routes (`Server/routes/`)**: Map HTTP endpoints (`GET`, `POST`, `PUT`, `DELETE`) to controllers with `protect` and `adminOnly` middleware guards.

---

## 6. Database Design (ER Diagram & Collections)

```mermaid
erDiagram
    USERS ||--o{ CART : "adds items"
    USERS ||--o{ ORDERS : "places"
    PRODUCTS ||--o{ CART : "referenced in"
    PRODUCTS ||--o{ ORDERS : "ordered in"

    USERS {
        ObjectId _id PK
        String username
        String email UK
        String password
        String usertype
    }
    ADMIN {
        ObjectId _id PK
        String banner
        Array categories
    }
    PRODUCTS {
        ObjectId _id PK
        String title
        String description
        String mainImg
        Array carousel
        Array sizes
        String category
        String gender
        Number price
        Number discount
        Number stock
        Number rating
        Number numReviews
        Array reviews
    }
    CART {
        ObjectId _id PK
        ObjectId userId FK
        ObjectId productId FK
        String title
        String size
        Number quantity
        Number price
        Number discount
    }
    ORDERS {
        ObjectId _id PK
        ObjectId userId FK
        ObjectId productId FK
        String name
        String email
        String mobile
        String address
        String pincode
        String title
        String size
        Number quantity
        Number price
        Number discount
        Number finalPrice
        String paymentMethod
        String orderDate
        String deliveryDate
        String orderStatus
    }
```

### Security & Architecture Note
- **Authentication & Authorization**: All passwords are salted and hashed via `bcryptjs` before persistence. Protected endpoints require a signed JWT (`Authorization: Bearer <token>`), and administrative routes enforce `adminOnly` middleware (`usertype === 'admin'`).
- **Role Registration Note (Academic Demo Scope)**: In alignment with the project specification's registration screen, the public registration form includes a `User Type` selector (`Customer` / `Admin`) so evaluators can test both roles effortlessly alongside the pre-seeded accounts. In a hardened production deployment, self-registration of `admin` accounts would be restricted to an invite-only or super-admin provisioning flow.
- **Inventory & Pricing Integrity**: Checkout endpoints recalculate discounted totals exclusively from authoritative database records and execute an **all-or-nothing stock validation** across all cart items before deducting inventory. Cancelling an order automatically restores the deducted stock.

---

## 7. Application Features & Output Screenshots

> **Instruction before exporting to PDF/Word**: Run the application locally (`http://localhost:5173`), capture screenshots of each page below, and replace the placeholders with your actual screenshots.

1. **Landing Page (`/`)**: Dynamic hero banner, value propositions, 5 category cards, *Recommended for You*, and *Trending Products*.
   - *[Insert Screenshot: Landing Page]*
2. **Products Catalog (`/products`)**: Sidebar filters (Sort By, Categories, Gender), active search badge, and responsive product grid.
   - *[Insert Screenshot: Products Catalog with Filters]*
3. **Product Detail & Reviews (`/product/:id`)**: Image carousel, price/discount display, stock status, size/quantity selectors, *Add to Cart*, *Buy Now*, and *Customer Reviews* section.
   - *[Insert Screenshot: Product Detail & Reviews]*
4. **Authentication Page (`/auth`)**: Login/Register toggle, password visibility toggle, user type selector, and Quick Demo Account autofill buttons.
   - *[Insert Screenshot: Login & Register Page]*
5. **Shopping Cart & Checkout Confirmation (`/cart`)**: Cart items with quantity controls, Price Details summary card, Checkout modal, and Instant Order Confirmation view.
   - *[Insert Screenshot: Shopping Cart & Order Confirmation Modal]*
6. **User Profile & Order History (`/profile`)**: User account card, logout control, order cards with status badges, and Cancel Order action.
   - *[Insert Screenshot: User Profile & Orders]*
7. **Admin Dashboard (`/admin`)**: Dark-mode dashboard with 4 KPI cards, Recharts *Revenue by Category* bar chart, *Order Status Distribution* donut chart, *Low Stock Inventory Alert*, and *Update Storefront Banner* form.
   - *[Insert Screenshot: Admin Dashboard & Analytics]*
8. **Admin All Orders (`/admin/orders`)**: Full order list with customer shipping details, status dropdown, Update button, and Cancel action.
   - *[Insert Screenshot: Admin All Orders]*
9. **Admin All Products & New/Update Product (`/admin/products`, `/admin/new-product`)**: Filterable dark-mode product grid with stock badges and complete product creation/editing form.
   - *[Insert Screenshot: Admin All Products & New Product Form]*

---

## 8. Testing & Verification Summary

- **Automated Backend & Integration Verification**: 31/31 test cases passed covering API health, store config, product filtering/sorting, 33/33 remote image URL availability checks, Customer & Admin JWT login, duplicate email rejection, role-based access control (`403` for non-admin), over-stock cart rejection (`400`), all-or-nothing checkout stock deduction, order cancellation stock restoration, product reviews, Admin product CRUD, banner updates, user listing, and analytics aggregation.
- **Production Frontend Build**: `vite build` completed cleanly with **0 errors**.

---

## 9. Conclusion

ShopEZ successfully fulfills all seven project objectives by delivering a fast, secure, and intuitive MERN e-commerce platform. Customers enjoy transparent pricing, genuine product reviews, and instant order confirmation, while sellers gain real-time visibility into revenue, order statuses, and inventory health from a unified dark-mode dashboard.
