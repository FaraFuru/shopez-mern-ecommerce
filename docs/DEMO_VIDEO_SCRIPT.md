# ShopEZ — Project Demonstration Video Script (4–5 Minutes)

> **Preparation Before Recording**:
> 1. Run `npm run seed` inside `Server/` so the database starts clean.
> 2. Start Backend (`cd Server; npm run dev` → `http://localhost:8000`) and Frontend (`cd Client; npm run dev` → `http://localhost:5173`).
> 3. Open Chrome at `http://localhost:5173` in full window (100% zoom) and start screen recording (OBS Studio / Windows Snipping Tool / Clipchamp).

---

## Segment 1 — Intro & Landing Page (0:00 – 0:45)
1. **Show Landing Page (`/`)**:
   - Point out the **ShopEZ Navbar** (Logo, Search Bar, Products link, Login button).
   - Highlight the **Dynamic Hero Banner** (managed from the Admin Dashboard).
   - Scroll slowly through the **5 Category Cards** (*Fashion, Electronics, Mobiles, Groceries, Sports-Equipment*), **Recommended for You**, and **Trending Products** with discount badges and star ratings.
   - *Narration cue*: *"Hello! This is ShopEZ, a full-stack MERN e-commerce platform built with MongoDB Atlas, Express.js, React, and Node.js."*

## Segment 2 — Customer Login, Discovery & Reviews (0:45 – 1:45)
2. **Authentication (`/auth`)**:
   - Click **Login** → show the Login/Register toggle and the **Quick Demo Accounts** section.
   - Click **Customer Demo** (autofills `customer@shopez.com` / `customer123`) → click **Sign In**.
   - Show the Navbar updating with the user's name (`Alex Mercer`) and Cart icon.
3. **Catalog Filtering & Search (`/products`)**:
   - Click a Category card (e.g., **Fashion**) or **Products**.
   - Toggle checkboxes in the **Filters Sidebar** (Category, Gender) and switch **Sort By** (*Price Low to High*, *Highest Discount*).
   - Type `Headphones` in the top search bar and press Enter to demonstrate live MongoDB search.
4. **Product Detail & Customer Review (`/product/:id`)**:
   - Click a product (e.g., *Studio Pro Wireless Noise-Canceling Headphones*).
   - Click the thumbnail images in the carousel, point out the real-time discount price and live stock badge.
   - Scroll to **Customer Reviews**, select 5 stars, type *"Amazing sound quality and super fast checkout!"*, and click **Submit Review** to show it saved live in MongoDB.

## Segment 3 — Cart, Secure Checkout & Profile Order Management (1:45 – 3:00)
5. **Add to Cart & Cart Page (`/cart`)**:
   - Select Size & Quantity (`1`) and click **Add to Cart** → point out the Cart badge updating to `1`.
   - Open **Cart** → show the **Price Details** card (*Total MRP, Discount on MRP, Delivery Charges, Final Price*).
   - Adjust quantity (`+` / `-`) to show live recalculation.
6. **Checkout & Instant Order Confirmation**:
   - Click **Place Order** → fill in Mobile (`+1 555-0192`), Pincode (`95112`), Address (`420 Tech Valley Drive, San Jose, CA`), pick a payment method (`Credit/Debit Card` or `UPI`), and click **Confirm & Pay**.
   - Pause 3 seconds on the **Order Confirmed!** instant confirmation dialog showing Order Reference ID and Estimated Delivery Date.
7. **User Profile & Cancel Order (`/profile`)**:
   - Click **View My Orders** → show user info card (`Username`, `Email`, `Total Orders`) and the newly placed order at the top.
   - Click **Cancel Order** on one order → show status changing immediately to `cancelled` (which automatically restores product stock).
   - Click **Logout**.

## Segment 4 — Admin / Seller Dashboard & Analytics (3:00 – 4:30)
8. **Admin Login (`/auth` → `/admin`)**:
   - Click **Admin Demo** (`admin@shopez.com` / `admin123`) → **Sign In** → show automatic redirect to the dark-mode **Seller Dashboard (`/admin`)**.
9. **Dashboard KPIs, Recharts Analytics & Banner Control**:
   - Highlight the 4 KPI Stat Cards (`Total Users`, `All Products`, `All Orders`, `Total Revenue`).
   - Hover over the **Revenue by Category** Bar Chart and **Order Status Distribution** Donut Chart.
   - Point out the **Low Stock Inventory Alert** listing products with `< 10` units left.
   - Briefly show the **Update Storefront Banner** preview & form.
10. **Users, Products & Order Fulfillment**:
    - Click **Users** (`/admin/users`) → show registered users table with role badges and order counts.
    - Click **Products** (`/admin/products`) → show filterable dark catalog with live stock badges, *Update*, and *Delete* buttons.
    - Click **New Product** (`/admin/new-product`) → briefly showcase the creation form (images, sizes, gender, category, price, discount, stock).
    - Click **Orders** (`/admin/orders`) → change an `order placed` order to `in-transit` and click **Update** → show instant confirmation toast & badge update.

## Segment 5 — Closing (4:30 – 4:45)
- Return briefly to `/admin` or `/` and wrap up: *"That concludes the ShopEZ demonstration—delivering a seamless experience for customers and data-driven management for sellers on the MERN stack. Thank you for watching!"*
