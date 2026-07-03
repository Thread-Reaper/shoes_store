# SHOES_STORE — Step-by-Step Task Plan

A sequential implementation guide for building the Shoes Store e-commerce platform. Work **one task at a time** with AI assistance. Complete all **YOU do** steps before asking AI to implement a task.

**Reference documents:**
- [SHOES_STORE_Project_Specification.md](./SHOES_STORE_Project_Specification.md) — full product spec
- [documentation.md](./documentation.md) — architecture overview

---

## How to Use This Document

1. **Read the task** — understand the goal and dependencies before starting.
2. **Complete manual steps** — check off every item under **YOU do** first.
3. **Ask AI to implement** — use the provided prompt at the bottom of each task.
4. **Verify** — run through the acceptance checklist before moving to the next task.
5. **Do not skip phases** — later tasks depend on earlier ones.

### Suggested AI prompt format

```
Implement Task X.Y from docs/plan_task.md.
Follow the project spec in docs/SHOES_STORE_Project_Specification.md.
Match existing code conventions. Do not implement tasks beyond X.Y.
```

### Current project state (starting point)

| Area | Status |
|------|--------|
| Frontend | Default Vite + React starter in `frontend/` |
| Backend | Minimal Express server in `backend/server.js` |
| Database | Not connected |
| Auth | Not configured |
| Deployment | Not configured |

---

## Architecture Overview

```mermaid
flowchart LR
  Browser[CustomerBrowser] --> Frontend[React_Vite_Vercel]
  Frontend --> API[Express_API_Render]
  API --> DB[(Supabase_PostgreSQL)]
  API --> Storage[Supabase_Storage]
  Frontend --> Auth[Supabase_Auth]
```

### Task dependency flow

```mermaid
flowchart TD
  P0[Phase0_AccountsSetup] --> P1[Phase1_Foundation]
  P1 --> P2[Phase2_Auth_Database]
  P2 --> P3[Phase3_Products]
  P3 --> P4[Phase4_Cart_Wishlist]
  P4 --> P5[Phase5_Checkout_Orders]
  P5 --> P6[Phase6_Admin_Dashboard]
  P6 --> P7[Phase7_Coupons_Discounts]
  P7 --> P8[Phase8_Reviews_QA_Newsletter]
  P8 --> P9[Phase9_Analytics_Notifications]
  P9 --> P10[Phase10_Deployment]
```

---

## Prerequisites Checklist (All Manual — Do Once)

Complete these **before Phase 1**. You can create accounts now and connect them fully during Phase 0 and Phase 10.

| # | Task | Where | Done |
|---|------|-------|------|
| P1 | Create a **GitHub** account (if needed) and a repository for this project | [github.com](https://github.com) | [ ] |
| P2 | Create a **Supabase** project (pick region closest to you) | [supabase.com](https://supabase.com) | [ ] |
| P3 | Copy Supabase **Project URL**, **anon key**, **service role key**, and **DB connection string** | Supabase → Project Settings → API / Database | [ ] |
| P4 | Enable **Email** provider in Supabase Auth | Supabase → Authentication → Providers | [ ] |
| P5 | Enable **Google OAuth** in Supabase Auth (detailed steps in Task 0.4) | Supabase → Authentication → Providers | [ ] |
| P6 | Create a **Google Cloud OAuth client** for Google login (detailed steps in Task 0.4) | [console.cloud.google.com](https://console.cloud.google.com) | [ ] |
| P7 | Create a **Render** account | [render.com](https://render.com) | [ ] |
| P8 | Create a **Vercel** account | [vercel.com](https://vercel.com) | [ ] |
| P9 | Install **Node.js 20+** and **Git** on your machine | [nodejs.org](https://nodejs.org) | [ ] |
| P10 | Prepare a **WhatsApp contact number** for checkout confirmation messages | Your phone / business number | [ ] |

---

## Phase 0: Accounts & Local Setup

### Task 0.1 — GitHub Repository

**Depends on:** Prerequisites P1, P9  
**Goal:** Project code is version-controlled and pushed to GitHub.

#### YOU do (manual):

- [ ] Create a new GitHub repository (e.g. `shoes-store`)
- [ ] Initialize git in the project root if not already done:
  ```bash
  cd o:\Projects\shoes_store
  git init
  git add .
  git commit -m "Initial project scaffold"
  git branch -M main
  git remote add origin https://github.com/YOUR_USERNAME/shoes-store.git
  git push -u origin main
  ```
- [ ] Confirm `frontend/`, `backend/`, and `docs/` are all pushed

#### AI does (optional — only if you ask):

- Add a root `README.md` with clone and run instructions

#### Verify before moving on:

- [ ] Repository is visible on GitHub
- [ ] `.env` files are **not** committed (check `.gitignore`)

#### Prompt to use with AI:

> "Implement Task 0.1 from docs/plan_task.md — add a root README with setup instructions."

---

### Task 0.2 — Environment Files

**Depends on:** Task 0.1, Prerequisites P2–P3  
**Goal:** Local environment variables are configured for frontend and backend.

#### YOU do (manual):

- [ ] Copy the templates from [Appendix A: Environment Variables](#appendix-a-environment-variables) into:
  - `backend/.env`
  - `frontend/.env`
- [ ] Fill in real values from your Supabase project dashboard
- [ ] Never commit `.env` files to GitHub

#### AI does:

- Create `backend/.env.example` and `frontend/.env.example` with documented placeholders
- Add comments explaining each variable

#### Verify before moving on:

- [ ] Both `.env` files exist locally with real Supabase credentials
- [ ] `.env.example` files exist and are safe to commit

#### Prompt to use with AI:

> "Implement Task 0.2 from docs/plan_task.md — create .env.example files for frontend and backend."

---

### Task 0.3 — Verify Local Dev Servers

**Depends on:** Task 0.2  
**Goal:** Frontend and backend both run locally without errors.

#### YOU do (manual):

- [ ] Install dependencies and start backend:
  ```bash
  cd backend
  npm install
  npm run dev
  ```
- [ ] In a second terminal, install and start frontend:
  ```bash
  cd frontend
  npm install
  npm run dev
  ```
- [ ] Open the frontend URL (usually `http://localhost:5173`)
- [ ] Confirm backend responds at `http://localhost:5000`

#### AI does (if needed):

- Fix port conflicts, CORS issues, or missing scripts

#### Verify before moving on:

- [ ] Backend logs "Server running on port ..."
- [ ] Frontend loads in the browser
- [ ] No console errors on initial load

#### Prompt to use with AI:

> "Implement Task 0.3 from docs/plan_task.md — fix local dev server issues."

---

### Task 0.4 — Supabase & Google OAuth Setup (Detailed Manual Guide)

**Depends on:** Prerequisites P2, P4, P5, P6  
**Goal:** Google login and email login are configured in Supabase before auth code is written.

#### YOU do (manual):

**Part A — Supabase project basics**

- [ ] Go to [supabase.com/dashboard](https://supabase.com/dashboard) → New Project
- [ ] Choose organization, project name (`shoes-store`), database password, and region
- [ ] Wait for project provisioning (~2 minutes)
- [ ] Go to **Project Settings → API** and copy:
  - Project URL → `SUPABASE_URL` / `VITE_SUPABASE_URL`
  - `anon` public key → `VITE_SUPABASE_ANON_KEY`
  - `service_role` secret key → `SUPABASE_SERVICE_ROLE_KEY` (backend only, never expose to frontend)
- [ ] Go to **Project Settings → Database → Connection string → URI** and copy:
  - Connection string → `DATABASE_URL` (replace `[YOUR-PASSWORD]` with your DB password)

**Part B — Enable Email auth**

- [ ] Go to **Authentication → Providers → Email**
- [ ] Enable Email provider
- [ ] (Optional) Disable "Confirm email" for faster local testing; re-enable for production

**Part C — Enable Google OAuth**

- [ ] Go to [Google Cloud Console](https://console.cloud.google.com)
- [ ] Create a new project (or select existing) → **APIs & Services → Credentials**
- [ ] Click **Create Credentials → OAuth client ID**
- [ ] Application type: **Web application**
- [ ] Name: `Shoes Store Auth`
- [ ] Authorized JavaScript origins:
  - `http://localhost:5173` (local dev)
  - Your Vercel URL later (e.g. `https://shoes-store.vercel.app`)
- [ ] Authorized redirect URIs — copy from Supabase:
  - Go to Supabase → **Authentication → Providers → Google**
  - Copy the **Callback URL** shown (format: `https://YOUR_PROJECT.supabase.co/auth/v1/callback`)
  - Paste it into Google Cloud redirect URIs
  - Also add `http://localhost:5173` if Supabase docs suggest it for local dev
- [ ] Copy **Client ID** and **Client Secret** from Google Cloud
- [ ] Paste them into Supabase → **Authentication → Providers → Google** → Save

**Part D — Auth redirect URLs in Supabase**

- [ ] Go to **Authentication → URL Configuration**
- [ ] Site URL: `http://localhost:5173` (change to Vercel URL in Phase 10)
- [ ] Redirect URLs — add:
  - `http://localhost:5173/**`
  - Your production Vercel URL later (e.g. `https://shoes-store.vercel.app/**`)

#### AI does:

- Nothing in this task — this is entirely manual setup

#### Verify before moving on:

- [ ] Supabase dashboard shows Email and Google providers enabled
- [ ] Google Cloud OAuth client has correct redirect URI
- [ ] All keys are saved in local `.env` files

#### Prompt to use with AI:

> Not applicable — complete manually, then proceed to Phase 1.

---

## Phase 1: Project Foundation

### Task 1.1 — Frontend Tooling & Folder Structure

**Depends on:** Task 0.3  
**Goal:** Frontend has Tailwind, React Router, state management, and organized folders.

#### YOU do (manual):

- [ ] Confirm Node.js 20+ is installed: `node --version`

#### AI does:

- Install and configure: Tailwind CSS, React Router, Zustand, axios (or fetch wrapper)
- Create folder structure:
  ```
  frontend/src/
    components/   # reusable UI components
    pages/        # route-level pages
    layouts/      # MainLayout, AdminLayout
    hooks/        # custom React hooks
    store/        # Zustand stores
    services/     # API and Supabase clients
    styles/       # global styles
    utils/        # helpers
  ```
- Remove default Vite starter boilerplate from `App.jsx`

#### Verify before moving on:

- [ ] `npm run dev` starts without errors
- [ ] Tailwind classes work (test with a styled element)
- [ ] Folder structure exists

#### Prompt to use with AI:

> "Implement Task 1.1 from docs/plan_task.md."

---

### Task 1.2 — Design System & Shared Components

**Depends on:** Task 1.1  
**Goal:** Brand design tokens and base UI components match the premium luxury aesthetic.

#### YOU do (manual):

- [ ] Review spec §2 Brand Identity — confirm black/white/gold palette is acceptable

#### AI does:

- Configure Tailwind theme:
  - Primary black (`#0a0a0a` or similar)
  - Gold accent (`#c9a227` or similar)
  - White/off-white backgrounds
  - Rounded corners, soft shadows, glassmorphism utilities
  - Modern typography (e.g. Inter, DM Sans, or similar)
- Create shared components: `Button`, `Input`, `Card`, `Navbar`, `Footer`, `LoadingSpinner`, `Badge`
- Add smooth transition/animation utilities

#### Verify before moving on:

- [ ] Components render with correct brand colors
- [ ] Navbar and Footer appear on a test page
- [ ] Layout is responsive on mobile width

#### Prompt to use with AI:

> "Implement Task 1.2 from docs/plan_task.md."

---

### Task 1.3 — App Routing Skeleton

**Depends on:** Task 1.2  
**Goal:** All main routes exist with placeholder pages and layouts.

#### YOU do (manual):

- [ ] None

#### AI does:

- Set up React Router with routes:
  | Path | Page | Layout |
  |------|------|--------|
  | `/` | Home | MainLayout |
  | `/products` | Product Listing | MainLayout |
  | `/products/:slug` | Product Detail | MainLayout |
  | `/cart` | Cart | MainLayout |
  | `/checkout` | Checkout | MainLayout |
  | `/compare` | Product Comparison | MainLayout |
  | `/login` | Login | MainLayout |
  | `/register` | Register | MainLayout |
  | `/profile` | User Profile | MainLayout |
  | `/profile/orders` | Order History | MainLayout |
  | `/profile/wishlist` | Wishlist | MainLayout |
  | `/profile/addresses` | Addresses | MainLayout |
  | `/admin` | Admin Dashboard | AdminLayout |
  | `/admin/*` | Admin sub-pages | AdminLayout |
- Create `MainLayout` (customer-facing) and `AdminLayout` (dashboard shell)
- Add 404 Not Found page

#### Verify before moving on:

- [ ] Every route navigates without error
- [ ] Navbar links work
- [ ] Admin routes use a different layout

#### Prompt to use with AI:

> "Implement Task 1.3 from docs/plan_task.md."

---

### Task 1.4 — Backend Foundation

**Depends on:** Task 0.2  
**Goal:** Express API is structured, connects to Supabase PostgreSQL, and has health check.

#### YOU do (manual):

- [ ] Confirm `DATABASE_URL` is set in `backend/.env`

#### AI does:

- Restructure backend:
  ```
  backend/
    config/       # db, env config
    routes/       # route definitions
    controllers/  # request handlers
    middleware/   # auth, error handling
    db/           # migrations SQL files
    utils/        # helpers
    server.js     # entry point
  ```
- Add: `cors`, `express.json()`, centralized error handler
- Create PostgreSQL connection pool via `pg` using `DATABASE_URL`
- Add `GET /api/health` returning `{ status: "ok", db: "connected" }`
- Configure CORS to allow `http://localhost:5173`

#### Verify before moving on:

- [ ] `GET http://localhost:5000/api/health` returns success JSON
- [ ] Database connection confirmed in health response
- [ ] CORS allows frontend requests

#### Prompt to use with AI:

> "Implement Task 1.4 from docs/plan_task.md."

---

## Phase 2: Authentication & Database

### Task 2.1 — Core Database Schema (Profiles & Addresses)

**Depends on:** Task 1.4, Task 0.4  
**Goal:** User profile and address tables exist in Supabase.

#### YOU do (manual):

- [ ] After AI generates the SQL migration file, open Supabase → **SQL Editor**
- [ ] Paste and run the migration
- [ ] Confirm tables appear in **Table Editor**

#### AI does:

- Create `backend/db/migrations/001_profiles_addresses.sql` with:
  - `profiles` — extends `auth.users`: id (FK), full_name, username, email, phone, location, avatar_url, role (`customer` | `admin`), created_at, updated_at
  - `addresses` — id, user_id, label, street, city, state, postal_code, country, is_default, created_at
- Add trigger to auto-create profile row on new user signup (Supabase trigger or backend hook)
- Add RLS policies appropriate for user-owned data

#### Verify before moving on:

- [ ] `profiles` and `addresses` tables exist in Supabase
- [ ] RLS is enabled

#### Prompt to use with AI:

> "Implement Task 2.1 from docs/plan_task.md."

---

### Task 2.2 — Supabase Auth on Frontend

**Depends on:** Task 2.1, Task 0.4  
**Goal:** Users can register, log in with email, and log in with Google.

#### YOU do (manual):

- [ ] Confirm Google OAuth is configured (Task 0.4)
- [ ] Test Google login in Supabase dashboard if issues arise

#### AI does:

- Install `@supabase/supabase-js`
- Create `frontend/src/services/supabase.js` client
- Build Login page: email/password form + Google OAuth button
- Build Register page: email/password signup
- Add auth state listener (session persistence)
- Store session in Zustand auth store
- Redirect to profile completion if profile is incomplete

#### Verify before moving on:

- [ ] Email registration creates a user in Supabase Auth
- [ ] Email login works
- [ ] Google login redirects and returns authenticated session
- [ ] Logout clears session

#### Prompt to use with AI:

> "Implement Task 2.2 from docs/plan_task.md."

---

### Task 2.3 — Auth Middleware on Backend

**Depends on:** Task 2.2  
**Goal:** Protected API routes verify Supabase JWT and attach user to request.

#### YOU do (manual):

- [ ] None

#### AI does:

- Create `middleware/auth.js` — verify Bearer token against Supabase JWT
- Attach `req.user` with id, email, role from profiles table
- Create `middleware/admin.js` — require `role === 'admin'`
- Apply auth middleware to protected route groups

#### Verify before moving on:

- [ ] Protected endpoint returns 401 without token
- [ ] Valid token returns user data
- [ ] Admin middleware blocks non-admin users

#### Prompt to use with AI:

> "Implement Task 2.3 from docs/plan_task.md."

---

### Task 2.4 — Profile Completion Flow

**Depends on:** Task 2.3  
**Goal:** New users complete required profile fields after first login.

#### YOU do (manual):

- [ ] None

#### AI does:

- Profile completion form: full name, username, email, phone, location, optional profile picture
- Upload avatar to Supabase Storage (`profile-images` bucket — create bucket in Task 3.3 or stub for now)
- API routes:
  - `GET /api/users/me` — current user profile
  - `PATCH /api/users/me` — update profile
  - `POST /api/users/profile` — initial profile creation
- Redirect guard: incomplete profile → `/profile/complete`

#### Verify before moving on:

- [ ] New user is prompted to complete profile
- [ ] Profile saves to `profiles` table
- [ ] Avatar upload works (or gracefully deferred to Task 3.3)

#### Prompt to use with AI:

> "Implement Task 2.4 from docs/plan_task.md."

---

### Task 2.5 — Role-Based Route Guards

**Depends on:** Task 2.4  
**Goal:** Frontend and backend enforce customer vs admin access.

#### YOU do (manual):

- [ ] None

#### AI does:

- Frontend `ProtectedRoute` component — requires auth
- Frontend `AdminRoute` component — requires admin role
- Apply guards:
  - `/checkout`, `/profile/*` → requires auth (customer)
  - `/admin/*` → requires admin
- Guest users can browse all public pages

#### Verify before moving on:

- [ ] Unauthenticated user redirected from `/checkout` to `/login`
- [ ] Customer cannot access `/admin`
- [ ] Guest can browse `/products`

#### Prompt to use with AI:

> "Implement Task 2.5 from docs/plan_task.md."

---

### Task 2.6 — Seed Admin User

**Depends on:** Task 2.5  
**Goal:** Your account has admin role for dashboard access.

#### YOU do (manual):

- [ ] Register/login with your account via the app
- [ ] Open Supabase → **Table Editor → profiles**
- [ ] Find your row and set `role` to `admin`
- [ ] Log out and log back in to refresh session/role

#### AI does:

- Nothing — manual database update

#### Verify before moving on:

- [ ] You can access `/admin` routes
- [ ] Backend admin endpoints accept your token

#### Prompt to use with AI:

> Not applicable — manual step only.

---

## Phase 3: Products & Categories

### Task 3.1 — Category Schema

**Depends on:** Task 2.1  
**Goal:** Categories and subcategories tables exist.

#### YOU do (manual):

- [ ] Run migration in Supabase SQL Editor

#### AI does:

- Create `002_categories.sql`:
  - `categories` — id, name, slug, description, image_url, sort_order, is_active, created_at
  - `subcategories` — id, category_id (FK), name, slug, description, is_active, created_at

#### Verify before moving on:

- [ ] Both tables visible in Supabase Table Editor

#### Prompt to use with AI:

> "Implement Task 3.1 from docs/plan_task.md."

---

### Task 3.2 — Product Schema

**Depends on:** Task 3.1  
**Goal:** Products, images, and variants tables exist.

#### YOU do (manual):

- [ ] Run migration in Supabase SQL Editor

#### AI does:

- Create `003_products.sql`:
  - `products` — id, name, slug, description, brand, gender, category_id, subcategory_id, base_price, material, weight, features (JSONB), specs (JSONB), is_featured, is_active, view_count, sold_count, avg_rating, created_at
  - `product_images` — id, product_id, url, alt_text, sort_order, is_primary
  - `product_variants` — id, product_id, size, color, edition, sku, price, stock, is_active

#### Verify before moving on:

- [ ] All three tables exist with correct foreign keys

#### Prompt to use with AI:

> "Implement Task 3.2 from docs/plan_task.md."

---

### Task 3.3 — Supabase Storage Buckets

**Depends on:** Task 0.4  
**Goal:** File storage buckets exist for images and invoices.

#### YOU do (manual):

- [ ] Go to Supabase → **Storage → New bucket** and create:

  | Bucket | Public | Purpose |
  |--------|--------|---------|
  | `product-images` | Yes | Product gallery photos |
  | `profile-images` | Yes | User avatars |
  | `invoices` | No | Generated order bills |
  | `banners` | Yes | Hero/promotional banners |

- [ ] For each public bucket, add policy: authenticated users can upload; public can read
- [ ] For `invoices`, restrict read to owner + admin

#### AI does:

- Create `backend/utils/storage.js` — upload, delete, get public URL helpers
- Wire profile avatar upload (if deferred from Task 2.4)

#### Verify before moving on:

- [ ] All four buckets exist
- [ ] Test upload returns a valid URL

#### Prompt to use with AI:

> "Implement Task 3.3 from docs/plan_task.md."

---

### Task 3.4 — Admin: Category CRUD

**Depends on:** Task 3.1, Task 2.6  
**Goal:** Admin can create, edit, and delete categories and subcategories.

#### YOU do (manual):

- [ ] None

#### AI does:

- API routes (admin-only):
  - `GET /api/admin/categories`
  - `POST /api/admin/categories`
  - `PATCH /api/admin/categories/:id`
  - `DELETE /api/admin/categories/:id`
  - Same for `/api/admin/subcategories`
- Admin UI: Categories page with list, create form, edit modal

#### Verify before moving on:

- [ ] Admin can create a category (e.g. "Sneakers")
- [ ] Admin can add subcategory (e.g. "Running")
- [ ] Changes persist in database

#### Prompt to use with AI:

> "Implement Task 3.4 from docs/plan_task.md."

---

### Task 3.5 — Admin: Product CRUD

**Depends on:** Task 3.2, Task 3.3, Task 3.4  
**Goal:** Admin can manage products with images and variants.

#### YOU do (manual):

- [ ] None

#### AI does:

- API routes (admin-only):
  - `GET /api/admin/products`
  - `POST /api/admin/products` — with images + variants
  - `GET /api/admin/products/:id`
  - `PATCH /api/admin/products/:id`
  - `DELETE /api/admin/products/:id`
- Admin UI: Products list, create/edit form with:
  - Multi-image upload
  - Variant rows (size, color, edition, SKU, price, stock)
  - Category/subcategory selectors

#### Verify before moving on:

- [ ] Admin can create a product with at least 2 images and 2 variants
- [ ] Product appears in database with correct relations

#### Prompt to use with AI:

> "Implement Task 3.5 from docs/plan_task.md."

---

### Task 3.6 — Customer: Product Listing Page

**Depends on:** Task 3.5  
**Goal:** Customers can browse, sort, and filter products.

#### YOU do (manual):

- [ ] Add at least 5–10 sample products via admin (or ask AI to seed data)

#### AI does:

- API: `GET /api/products` with query params:
  - Sort: price_asc, price_desc, newest, best_selling, highest_rated, discount
  - Filters: brand, gender, size, color, category, subcategory, availability, discounted, rating, price_min, price_max
  - Pagination or cursor-based infinite scroll
- Frontend: Product listing page with grid, filter sidebar/drawer, sort dropdown, pagination

#### Verify before moving on:

- [ ] Products display in responsive grid
- [ ] Sorting changes order correctly
- [ ] At least 3 filters work independently

#### Prompt to use with AI:

> "Implement Task 3.6 from docs/plan_task.md."

---

### Task 3.7 — Customer: Product Detail Page

**Depends on:** Task 3.6  
**Goal:** Full product page with gallery, variants, and related products.

#### YOU do (manual):

- [ ] None

#### AI does:

- API: `GET /api/products/:slug`
- Frontend product detail page:
  - Image gallery with zoom
  - Size/color/edition variant selector
  - Stock availability per variant
  - Description, specifications, material, weight, features
  - Delivery and return policy sections
  - Similar products section
  - "Frequently bought together" placeholder section
  - Add to Cart button (wired in Phase 4)

#### Verify before moving on:

- [ ] Product detail loads by slug
- [ ] Variant selection updates price/stock display
- [ ] Gallery zoom works

#### Prompt to use with AI:

> "Implement Task 3.7 from docs/plan_task.md."

---

### Task 3.8 — Search System

**Depends on:** Task 3.6  
**Goal:** Live search with suggestions and search history.

#### YOU do (manual):

- [ ] None

#### AI does:

- API: `GET /api/products/search?q=` — keyword, brand, category search with typo tolerance (ILIKE or pg_trgm)
- Frontend: Search bar in Navbar with debounced live suggestions dropdown
- Search results page
- Search history stored in localStorage (last 10 searches)

#### Verify before moving on:

- [ ] Typing shows suggestions within 300ms debounce
- [ ] Search results page displays matching products
- [ ] Recent searches appear on focus

#### Prompt to use with AI:

> "Implement Task 3.8 from docs/plan_task.md."

---

### Task 3.9 — Home Page

**Depends on:** Task 3.6  
**Goal:** Home page showcases products and brand identity.

#### YOU do (manual):

- [ ] Add 1–2 banner images to `banners` bucket (optional)

#### AI does:

- Home page sections:
  - Hero banner (from `banners` bucket or placeholder)
  - Featured products
  - New arrivals
  - Trending products
  - Best sellers
  - Current promotions
  - Categories grid
  - Newsletter signup CTA (form wired in Task 8.4)

#### Verify before moving on:

- [ ] All sections render with real or placeholder data
- [ ] Page is responsive and matches brand design
- [ ] Links navigate to product listing/detail

#### Prompt to use with AI:

> "Implement Task 3.9 from docs/plan_task.md."

---

## Phase 4: Cart, Wishlist & Comparison

### Task 4.1 — Cart Schema

**Depends on:** Task 3.2, Task 2.1  
**Goal:** Cart tables exist for logged-in customers.

#### YOU do (manual):

- [ ] Run migration in Supabase SQL Editor

#### AI does:

- Create `004_cart.sql`:
  - `carts` — id, user_id, coupon_code, created_at, updated_at
  - `cart_items` — id, cart_id, product_variant_id, quantity, saved_for_later (boolean), created_at
- Note: Guest users can browse but cannot purchase (spec §4); cart requires login

#### Verify before moving on:

- [ ] Tables exist with foreign keys to users and product_variants

#### Prompt to use with AI:

> "Implement Task 4.1 from docs/plan_task.md."

---

### Task 4.2 — Cart API + UI

**Depends on:** Task 4.1, Task 3.7  
**Goal:** Logged-in customers can manage their cart.

#### YOU do (manual):

- [ ] None

#### AI does:

- API routes (auth required):
  - `GET /api/cart`
  - `POST /api/cart/items` — add item
  - `PATCH /api/cart/items/:id` — update quantity or save for later
  - `DELETE /api/cart/items/:id` — remove item
- Cart page UI:
  - Item list with image, name, variant, price, quantity controls
  - Remove and "Save for later" actions
  - Price breakdown: subtotal, discount placeholder, estimated delivery
  - Proceed to Checkout button

#### Verify before moving on:

- [ ] Add to cart from product detail works
- [ ] Quantity update recalculates totals
- [ ] Save for later moves item to separate section

#### Prompt to use with AI:

> "Implement Task 4.2 from docs/plan_task.md."

---

### Task 4.3 — Wishlist

**Depends on:** Task 4.2  
**Goal:** Customers can save products to wishlist.

#### YOU do (manual):

- [ ] Run migration when AI provides SQL

#### AI does:

- Create `wishlists` table — id, user_id, product_id, created_at (unique user+product)
- API routes:
  - `GET /api/wishlist`
  - `POST /api/wishlist` — add product
  - `DELETE /api/wishlist/:productId`
  - `POST /api/wishlist/:productId/move-to-cart`
- Profile wishlist page + heart icon on product cards
- Out-of-stock badge on wishlist items

#### Verify before moving on:

- [ ] Add/remove wishlist items works
- [ ] Move to cart transfers item correctly

#### Prompt to use with AI:

> "Implement Task 4.3 from docs/plan_task.md."

---

### Task 4.4 — Product Comparison

**Depends on:** Task 3.7  
**Goal:** Compare up to 4 products side by side.

#### YOU do (manual):

- [ ] None

#### AI does:

- Zustand compare store (max 4 products)
- "Compare" button on product cards
- Comparison page at `/compare` showing table:
  - Price, rating, brand, sizes, colors, materials, weight, features
- Remove individual products from comparison
- Clear all button

#### Verify before moving on:

- [ ] Cannot add more than 4 products
- [ ] Comparison table shows accurate data
- [ ] Works for guest users (spec allows guest compare)

#### Prompt to use with AI:

> "Implement Task 4.4 from docs/plan_task.md."

---

## Phase 5: Checkout & Orders

### Task 5.1 — Address Management

**Depends on:** Task 2.1  
**Goal:** Customers manage multiple shipping addresses.

#### YOU do (manual):

- [ ] None (addresses table created in Task 2.1)

#### AI does:

- API routes (auth required):
  - `GET /api/users/addresses`
  - `POST /api/users/addresses`
  - `PATCH /api/users/addresses/:id`
  - `DELETE /api/users/addresses/:id`
  - `PATCH /api/users/addresses/:id/default`
- Profile → Addresses page: list, add, edit, delete, set default

#### Verify before moving on:

- [ ] User can add multiple addresses
- [ ] Only one default address at a time
- [ ] Default address auto-fills at checkout

#### Prompt to use with AI:

> "Implement Task 5.1 from docs/plan_task.md."

---

### Task 5.2 — Order Schema

**Depends on:** Task 4.1  
**Goal:** Orders and order items tables exist.

#### YOU do (manual):

- [ ] Run migration in Supabase SQL Editor

#### AI does:

- Create `005_orders.sql`:
  - `orders` — id, user_id, address_id, status (enum: pending, confirmed, processing, ready_for_shipment, shipped, delivered, cancelled, returned), subtotal, discount_amount, coupon_code, total, invoice_url, notes, created_at, updated_at
  - `order_items` — id, order_id, product_variant_id, product_name, variant_details, quantity, unit_price, total_price

#### Verify before moving on:

- [ ] Tables exist with correct status enum
- [ ] Foreign keys to users, addresses, product_variants

#### Prompt to use with AI:

> "Implement Task 5.2 from docs/plan_task.md."

---

### Task 5.3 — Checkout Flow

**Depends on:** Task 5.1, Task 5.2, Task 4.2  
**Goal:** Customer can place an order with manual payment workflow.

#### YOU do (manual):

- [ ] Set `WHATSAPP_NUMBER` in backend `.env` (e.g. `+8801XXXXXXXXX`)

#### AI does:

- Checkout page (auth required):
  1. Review cart items and totals
  2. Select/confirm shipping address (default pre-selected)
  3. Place order button
- On order placement:
  - Create order + order_items in transaction
  - Decrement variant stock (inventory auto-update per spec §15)
  - Mark product out of stock when stock reaches 0
  - Clear cart
- Order confirmation page:
  - Order number and summary
  - WhatsApp contact info with pre-filled message link
  - "Admin will contact you for payment" message

#### Verify before moving on:

- [ ] Order creates successfully with status `pending`
- [ ] Stock decreases by ordered quantity
- [ ] Confirmation page shows WhatsApp link
- [ ] Guest cannot access checkout

#### Prompt to use with AI:

> "Implement Task 5.3 from docs/plan_task.md."

---

### Task 5.4 — Bill/Invoice Generation

**Depends on:** Task 5.3, Task 3.3  
**Goal:** Order bill image is generated and stored.

#### YOU do (manual):

- [ ] Review generated bill format after first test order
- [ ] Confirm invoice uploads to `invoices` bucket in Supabase Storage

#### AI does:

- Generate bill image (HTML canvas, PDFKit, or similar) with:
  - Store name/logo
  - Order ID, date
  - Customer name and address
  - Line items with prices
  - Subtotal, discounts, total
- Upload to Supabase `invoices` bucket
- Save `invoice_url` on order record
- Customer can view/download bill from order detail page

#### Verify before moving on:

- [ ] Bill generates on order creation
- [ ] Invoice URL is accessible to order owner and admin

#### Prompt to use with AI:

> "Implement Task 5.4 from docs/plan_task.md."

---

### Task 5.5 — Order Tracking (Customer)

**Depends on:** Task 5.3  
**Goal:** Customers view order history and status.

#### YOU do (manual):

- [ ] None

#### AI does:

- API: `GET /api/orders`, `GET /api/orders/:id`
- Profile → Orders page: list with status badges
- Order detail page: items, totals, status timeline, invoice download

#### Verify before moving on:

- [ ] Customer sees their orders only
- [ ] Status timeline reflects order progression

#### Prompt to use with AI:

> "Implement Task 5.5 from docs/plan_task.md."

---

### Task 5.6 — Admin Order Management

**Depends on:** Task 5.5, Task 2.6  
**Goal:** Admin manages orders through fulfillment stages.

#### YOU do (manual):

- [ ] None

#### AI does:

- API (admin):
  - `GET /api/admin/orders` — filter by status, date
  - `GET /api/admin/orders/:id`
  - `PATCH /api/admin/orders/:id/status` — update status
- Admin Orders page: table with filters, status update dropdown
- Status flow: Pending → Confirmed → Processing → Ready for Shipment → Shipped → Delivered

#### Verify before moving on:

- [ ] Admin sees all orders
- [ ] Status updates persist and reflect on customer order page

#### Prompt to use with AI:

> "Implement Task 5.6 from docs/plan_task.md."

---

## Phase 6: Admin Dashboard

### Task 6.1 — Dashboard Layout & Navigation

**Depends on:** Task 2.6  
**Goal:** Admin dashboard has full navigation and overview page.

#### YOU do (manual):

- [ ] None

#### AI does:

- Admin sidebar navigation:
  - Dashboard, Orders, Products, Categories, Customers, Coupons, Discounts, Reviews, Inventory, Analytics, Newsletter, Settings
- Dashboard home: summary cards (total orders, revenue today, low stock count, pending reviews)
- Mobile-responsive admin layout

#### Verify before moving on:

- [ ] All sidebar links navigate to correct admin pages
- [ ] Dashboard shows real summary data

#### Prompt to use with AI:

> "Implement Task 6.1 from docs/plan_task.md."

---

### Task 6.2 — Customer Management

**Depends on:** Task 6.1  
**Goal:** Admin can view and manage customers.

#### YOU do (manual):

- [ ] None

#### AI does:

- API: `GET /api/admin/customers`, `GET /api/admin/customers/:id`
- Admin Customers page: searchable list, view profile detail, order history per customer

#### Verify before moving on:

- [ ] Customer list loads with pagination
- [ ] Customer detail shows profile and orders

#### Prompt to use with AI:

> "Implement Task 6.2 from docs/plan_task.md."

---

### Task 6.3 — Inventory Views

**Depends on:** Task 6.1, Task 5.3  
**Goal:** Admin monitors stock levels and alerts.

#### YOU do (manual):

- [ ] None

#### AI does:

- API: `GET /api/admin/inventory` — all variants with stock levels
- Admin Inventory page:
  - Stock table with product name, variant, current stock
  - Low stock alerts (configurable threshold, e.g. ≤ 5)
  - Out of stock highlights
  - Total inventory value calculation

#### Verify before moving on:

- [ ] Low stock items highlighted after test order reduces stock
- [ ] Out of stock products marked correctly

#### Prompt to use with AI:

> "Implement Task 6.3 from docs/plan_task.md."

---

## Phase 7: Coupons & Discounts

### Task 7.1 — Coupon Schema + API

**Depends on:** Task 5.2  
**Goal:** Admin can create and manage coupon codes.

#### YOU do (manual):

- [ ] Run migration in Supabase SQL Editor

#### AI does:

- Create `006_coupons.sql`:
  - `coupons` — id, code, type (percentage | fixed), value, min_order_amount, max_uses, used_count, product_id (nullable), category_id (nullable), user_id (nullable), starts_at, expires_at, is_active
- Admin CRUD API and UI
- Validation logic: expiry, usage limit, product/category/user restrictions

#### Verify before moving on:

- [ ] Admin can create coupon (e.g. `WELCOME10` — 10% off)
- [ ] Expired/invalid coupons rejected

#### Prompt to use with AI:

> "Implement Task 7.1 from docs/plan_task.md."

---

### Task 7.2 — Discount Schema + API

**Depends on:** Task 7.1  
**Goal:** Admin can run flash sales and category/product discounts.

#### YOU do (manual):

- [ ] Run migration in Supabase SQL Editor

#### AI does:

- Create `007_discounts.sql`:
  - `discounts` — id, name, type (flash | seasonal | category | product | clearance), value, product_id, category_id, starts_at, ends_at, is_active
- Admin CRUD API and UI
- Apply discounted prices on product listing and detail pages

#### Verify before moving on:

- [ ] Active discount shows reduced price on product page
- [ ] Expired discounts no longer apply

#### Prompt to use with AI:

> "Implement Task 7.2 from docs/plan_task.md."

---

### Task 7.3 — Cart Coupon Application

**Depends on:** Task 7.1, Task 4.2  
**Goal:** Customers apply coupon codes at checkout.

#### YOU do (manual):

- [ ] Create a test coupon via admin panel

#### AI does:

- API: `POST /api/cart/apply-coupon`, `DELETE /api/cart/coupon`
- Cart/checkout UI: coupon input field, apply/remove buttons
- Recalculate totals with discount applied
- Delivery estimation placeholder

#### Verify before moving on:

- [ ] Valid coupon reduces cart total
- [ ] Invalid coupon shows error message
- [ ] Coupon code saved on order at checkout

#### Prompt to use with AI:

> "Implement Task 7.3 from docs/plan_task.md."

---

## Phase 8: Reviews, Q&A & Newsletter

### Task 8.1 — Reviews Schema

**Depends on:** Task 5.2  
**Goal:** Reviews and review images tables exist.

#### YOU do (manual):

- [ ] Run migration in Supabase SQL Editor

#### AI does:

- Create `008_reviews.sql`:
  - `reviews` — id, product_id, user_id, order_id, rating (1–5), text, is_verified_purchase, is_approved, admin_response, created_at
  - `review_images` — id, review_id, url

#### Verify before moving on:

- [ ] Tables exist with foreign keys

#### Prompt to use with AI:

> "Implement Task 8.1 from docs/plan_task.md."

---

### Task 8.2 — Reviews (Customer + Admin)

**Depends on:** Task 8.1, Task 5.5  
**Goal:** Customers review purchased products; admin moderates.

#### YOU do (manual):

- [ ] Place a test order and mark it delivered to test verified purchase badge

#### AI does:

- API:
  - `POST /api/reviews` — submit review with optional images (auth, must have purchased)
  - `GET /api/products/:id/reviews`
  - Admin: `GET /api/admin/reviews`, `PATCH /api/admin/reviews/:id` (approve/reject/respond)
- Product detail page: reviews section with stars, text, images, verified badge
- Admin Reviews page: moderation queue, admin response form

#### Verify before moving on:

- [ ] Verified purchase badge shows for actual buyers
- [ ] Unapproved reviews hidden from public
- [ ] Admin can respond to reviews

#### Prompt to use with AI:

> "Implement Task 8.2 from docs/plan_task.md."

---

### Task 8.3 — Q&A System

**Depends on:** Task 3.7  
**Goal:** Customers ask questions; admin answers publicly.

#### YOU do (manual):

- [ ] Run migration when AI provides SQL

#### AI does:

- Create `questions` and `answers` tables
- API:
  - `POST /api/products/:id/questions` (auth)
  - `GET /api/products/:id/questions`
  - Admin: `POST /api/admin/questions/:id/answer`
- Product detail page: Q&A section

#### Verify before moving on:

- [ ] Customer can submit a question
- [ ] Admin answer appears publicly on product page

#### Prompt to use with AI:

> "Implement Task 8.3 from docs/plan_task.md."

---

### Task 8.4 — Newsletter & Product Requests

**Depends on:** Task 3.9  
**Goal:** Customers submit requests; admin views submissions.

#### YOU do (manual):

- [ ] Run migration when AI provides SQL

#### AI does:

- Create `newsletter_requests` table — id, user_id (nullable), type (newsletter | product_request | feature_request | feedback), message, email, created_at
- API: `POST /api/newsletter`, `GET /api/admin/newsletter-requests`
- Home page newsletter form + profile submission form
- Admin Newsletter page: inbox list

#### Verify before moving on:

- [ ] Form submission saves to database
- [ ] Admin sees submissions in dashboard

#### Prompt to use with AI:

> "Implement Task 8.4 from docs/plan_task.md."

---

## Phase 9: Analytics & Notifications

### Task 9.1 — Analytics Schema

**Depends on:** Task 5.2, Task 3.2  
**Goal:** Analytics data can be queried or snapshotted.

#### YOU do (manual):

- [ ] Run migration when AI provides SQL

#### AI does:

- Create `analytics_snapshots` table (optional daily snapshots) OR use live SQL aggregations
- Backend query helpers for:
  - Revenue: daily, weekly, monthly, yearly
  - Products: best/worst sellers, most viewed, conversion rate
  - Inventory: low stock count, out of stock count, total value
  - Customers: total, returning, average order value

#### Verify before moving on:

- [ ] Analytics queries return correct data with test orders

#### Prompt to use with AI:

> "Implement Task 9.1 from docs/plan_task.md."

---

### Task 9.2 — Analytics Dashboard

**Depends on:** Task 9.1, Task 6.1  
**Goal:** Admin sees visual analytics.

#### YOU do (manual):

- [ ] None

#### AI does:

- API: `GET /api/analytics/overview`, `GET /api/analytics/revenue`, etc.
- Admin Analytics page:
  - Revenue charts (daily/weekly/monthly/yearly toggle)
  - Best/worst sellers table
  - Customer metrics cards
  - Inventory summary

#### Verify before moving on:

- [ ] Charts render with real order data
- [ ] Date range filters work

#### Prompt to use with AI:

> "Implement Task 9.2 from docs/plan_task.md."

---

### Task 9.3 — Notifications

**Depends on:** Task 5.6, Task 6.3, Task 8.2  
**Goal:** In-app notifications for customers and admin.

#### YOU do (manual):

- [ ] Run migration when AI provides SQL

#### AI does:

- Create `notifications` table — id, user_id, type, title, message, is_read, link, created_at
- Create notifications on events:
  - Customer: order confirmed, shipped, delivered
  - Admin: new order, low stock, out of stock, new review, product request
- Notification bell in Navbar (customer) and AdminLayout
- Mark as read functionality

#### Verify before moving on:

- [ ] New order creates admin notification
- [ ] Status change creates customer notification
- [ ] Unread count displays correctly

#### Prompt to use with AI:

> "Implement Task 9.3 from docs/plan_task.md."

---

## Phase 10: Deployment & Production Testing

### Task 10.1 — Deploy Backend to Render (Detailed Manual Guide)

**Depends on:** All prior phases (or at minimum Phase 1.4+)  
**Goal:** Express API is live on Render.

#### YOU do (manual):

- [ ] Push latest code to GitHub
- [ ] Go to [render.com/dashboard](https://dashboard.render.com) → **New → Web Service**
- [ ] Connect your GitHub repository
- [ ] Configure service:

  | Setting | Value |
  |---------|-------|
  | Name | `shoes-store-api` |
  | Region | Same as Supabase if possible |
  | Branch | `main` |
  | Root Directory | `backend` |
  | Runtime | Node |
  | Build Command | `npm install` |
  | Start Command | `npm start` |
  | Instance Type | Free (or Starter for production) |

- [ ] Add **Environment Variables** (from Appendix A):
  - `DATABASE_URL`
  - `SUPABASE_URL`
  - `SUPABASE_SERVICE_ROLE_KEY`
  - `PORT` = `10000` (Render default) or leave unset if app reads `process.env.PORT`
  - `CORS_ORIGIN` = your Vercel URL (add after Task 10.2)
  - `WHATSAPP_NUMBER`
  - `NODE_ENV` = `production`

- [ ] Click **Create Web Service**
- [ ] Wait for deploy to complete; copy your Render URL (e.g. `https://shoes-store-api.onrender.com`)
- [ ] Test: visit `https://YOUR-RENDER-URL/api/health`

#### AI does:

- Ensure `server.js` reads `process.env.PORT`
- Add optional `render.yaml` Blueprint for reproducible deploys
- Document start command in backend README

#### Verify before moving on:

- [ ] `/api/health` returns OK on Render URL
- [ ] Database connection works in production

#### Prompt to use with AI:

> "Implement Task 10.1 from docs/plan_task.md — prepare backend for Render deployment."

---

### Task 10.2 — Deploy Frontend to Vercel (Detailed Manual Guide)

**Depends on:** Task 10.1  
**Goal:** React frontend is live on Vercel.

#### YOU do (manual):

- [ ] Go to [vercel.com/dashboard](https://vercel.com/dashboard) → **Add New → Project**
- [ ] Import your GitHub repository
- [ ] Configure project:

  | Setting | Value |
  |---------|-------|
  | Framework Preset | Vite |
  | Root Directory | `frontend` |
  | Build Command | `npm run build` |
  | Output Directory | `dist` |

- [ ] Add **Environment Variables**:

  | Variable | Value |
  |----------|-------|
  | `VITE_SUPABASE_URL` | Your Supabase project URL |
  | `VITE_SUPABASE_ANON_KEY` | Your Supabase anon key |
  | `VITE_API_URL` | Your Render backend URL (e.g. `https://shoes-store-api.onrender.com`) |
  | `VITE_WHATSAPP_NUMBER` | Your WhatsApp number |

- [ ] Click **Deploy**
- [ ] Copy your Vercel URL (e.g. `https://shoes-store.vercel.app`)

#### AI does:

- Add `frontend/vercel.json` for SPA routing:
  ```json
  {
    "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
  }
  ```
- Ensure all API calls use `import.meta.env.VITE_API_URL`

#### Verify before moving on:

- [ ] Site loads on Vercel URL
- [ ] Client-side routing works (refresh on `/products` does not 404)
- [ ] API calls reach Render backend

#### Prompt to use with AI:

> "Implement Task 10.2 from docs/plan_task.md — prepare frontend for Vercel deployment."

---

### Task 10.3 — Supabase Production Config

**Depends on:** Task 10.2  
**Goal:** Auth and CORS work in production.

#### YOU do (manual):

- [ ] Supabase → **Authentication → URL Configuration**:
  - Site URL: your Vercel URL (e.g. `https://shoes-store.vercel.app`)
  - Redirect URLs: add `https://shoes-store.vercel.app/**`
- [ ] Google Cloud Console → OAuth client:
  - Add Vercel URL to Authorized JavaScript origins
  - Confirm Supabase callback URI is in redirect URIs
- [ ] Render → Environment Variables:
  - Update `CORS_ORIGIN` to your Vercel URL
- [ ] Redeploy backend on Render after env change

#### AI does:

- Update Express CORS to whitelist production Vercel URL from `CORS_ORIGIN` env var
- Support multiple origins (localhost + production) for dev/prod parity

#### Verify before moving on:

- [ ] Google login works on production Vercel site
- [ ] Email login works on production
- [ ] No CORS errors in browser console

#### Prompt to use with AI:

> "Implement Task 10.3 from docs/plan_task.md — production CORS and auth config."

---

### Task 10.4 — End-to-End Production Test

**Depends on:** Task 10.3  
**Goal:** Full user journey works in production.

#### YOU do (manual):

Walk through this checklist on your **production Vercel URL**:

- [ ] **Guest:** Browse home, products, search, filters, product detail, compare (no login)
- [ ] **Register:** Create account with email or Google
- [ ] **Profile:** Complete profile, add address
- [ ] **Shop:** Add product to cart, apply coupon (if implemented)
- [ ] **Checkout:** Place order, see confirmation + WhatsApp link
- [ ] **Bill:** Invoice generates and is viewable
- [ ] **Admin:** Log in as admin, see new order notification
- [ ] **Fulfill:** Update order status through all stages
- [ ] **Customer:** See status updates and notifications
- [ ] **Review:** Submit product review after delivery
- [ ] **Mobile:** Repeat key flows on phone browser

#### AI does:

- Fix any bugs found during testing (one issue per AI session)

#### Verify before moving on:

- [ ] All checklist items pass
- [ ] No critical console or network errors

#### Prompt to use with AI:

> "Fix [describe specific bug] found during Task 10.4 production testing."

---

### Task 10.5 — Performance & Polish

**Depends on:** Task 10.4  
**Goal:** Production site is fast and polished.

#### YOU do (manual):

- [ ] Run Lighthouse audit in Chrome DevTools
- [ ] Note scores and issues to share with AI

#### AI does:

- Image lazy loading on product grids
- Route-based code splitting (React.lazy)
- Basic SEO: `<title>`, meta description, Open Graph tags per page
- Loading skeletons for data-fetching pages
- Error boundaries for graceful failures

#### Verify before moving on:

- [ ] Lighthouse Performance score ≥ 70
- [ ] No layout shift on image load
- [ ] Pages have meaningful titles

#### Prompt to use with AI:

> "Implement Task 10.5 from docs/plan_task.md."

---

## Appendix A: Environment Variables

### `frontend/.env` (local — do NOT commit)

```env
# Supabase (from Supabase Dashboard → Settings → API)
VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
VITE_SUPABASE_ANON_KEY=your_anon_key_here

# Backend API
# Local: http://localhost:5000
# Production: https://your-render-service.onrender.com
VITE_API_URL=http://localhost:5000

# WhatsApp contact shown after checkout
VITE_WHATSAPP_NUMBER=+8801XXXXXXXXX
```

### `frontend/.env.example` (safe to commit)

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_API_URL=http://localhost:5000
VITE_WHATSAPP_NUMBER=
```

### `backend/.env` (local — do NOT commit)

```env
# Server
PORT=5000
NODE_ENV=development

# CORS — comma-separated allowed origins
CORS_ORIGIN=http://localhost:5173

# Supabase PostgreSQL (Dashboard → Settings → Database → Connection string → URI)
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@db.YOUR_PROJECT_ID.supabase.co:5432/postgres

# Supabase API (Dashboard → Settings → API)
SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key_here

# WhatsApp number for order confirmations
WHATSAPP_NUMBER=+8801XXXXXXXXX

# Optional: if using custom JWT signing outside Supabase
# JWT_SECRET=your_random_secret_here
```

### `backend/.env.example` (safe to commit)

```env
PORT=5000
NODE_ENV=development
CORS_ORIGIN=http://localhost:5173
DATABASE_URL=
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
WHATSAPP_NUMBER=
```

### Production environment notes

| Variable | Where to set | Notes |
|----------|--------------|-------|
| `VITE_*` vars | Vercel → Project → Settings → Environment Variables | Rebuild required after change |
| Backend vars | Render → Service → Environment | Redeploy triggers automatically |
| `CORS_ORIGIN` | Render | Set to Vercel production URL |
| `DATABASE_URL` | Render | Use Supabase connection pooler URI for serverless if needed |

---

## Appendix B: Database Tables Checklist

Mark each table when its migration has been run in Supabase.

| # | Table | Migration Task | Done |
|---|-------|----------------|------|
| 1 | `profiles` | Task 2.1 | [ ] |
| 2 | `addresses` | Task 2.1 | [ ] |
| 3 | `categories` | Task 3.1 | [ ] |
| 4 | `subcategories` | Task 3.1 | [ ] |
| 5 | `products` | Task 3.2 | [ ] |
| 6 | `product_images` | Task 3.2 | [ ] |
| 7 | `product_variants` | Task 3.2 | [ ] |
| 8 | `carts` | Task 4.1 | [ ] |
| 9 | `cart_items` | Task 4.1 | [ ] |
| 10 | `orders` | Task 5.2 | [ ] |
| 11 | `order_items` | Task 5.2 | [ ] |
| 12 | `reviews` | Task 8.1 | [ ] |
| 13 | `review_images` | Task 8.1 | [ ] |
| 14 | `questions` | Task 8.3 | [ ] |
| 15 | `answers` | Task 8.3 | [ ] |
| 16 | `coupons` | Task 7.1 | [ ] |
| 17 | `discounts` | Task 7.2 | [ ] |
| 18 | `wishlists` | Task 4.3 | [ ] |
| 19 | `newsletter_requests` | Task 8.4 | [ ] |
| 20 | `analytics_snapshots` | Task 9.1 | [ ] |
| 21 | `notifications` | Task 9.3 | [ ] |

Note: Supabase `auth.users` is managed by Supabase Auth automatically.

---

## Appendix C: API Routes Checklist

Mark each route group as implemented.

### `/api/auth`
| Method | Route | Task | Done |
|--------|-------|------|------|
| — | Handled by Supabase client on frontend | Task 2.2 | [ ] |

### `/api/users`
| Method | Route | Task | Done |
|--------|-------|------|------|
| GET | `/api/users/me` | Task 2.4 | [ ] |
| PATCH | `/api/users/me` | Task 2.4 | [ ] |
| POST | `/api/users/profile` | Task 2.4 | [ ] |
| GET | `/api/users/addresses` | Task 5.1 | [ ] |
| POST | `/api/users/addresses` | Task 5.1 | [ ] |
| PATCH | `/api/users/addresses/:id` | Task 5.1 | [ ] |
| DELETE | `/api/users/addresses/:id` | Task 5.1 | [ ] |
| PATCH | `/api/users/addresses/:id/default` | Task 5.1 | [ ] |

### `/api/products`
| Method | Route | Task | Done |
|--------|-------|------|------|
| GET | `/api/products` | Task 3.6 | [ ] |
| GET | `/api/products/search` | Task 3.8 | [ ] |
| GET | `/api/products/:slug` | Task 3.7 | [ ] |
| GET | `/api/products/:id/reviews` | Task 8.2 | [ ] |
| POST | `/api/products/:id/questions` | Task 8.3 | [ ] |
| GET | `/api/products/:id/questions` | Task 8.3 | [ ] |

### `/api/cart`
| Method | Route | Task | Done |
|--------|-------|------|------|
| GET | `/api/cart` | Task 4.2 | [ ] |
| POST | `/api/cart/items` | Task 4.2 | [ ] |
| PATCH | `/api/cart/items/:id` | Task 4.2 | [ ] |
| DELETE | `/api/cart/items/:id` | Task 4.2 | [ ] |
| POST | `/api/cart/apply-coupon` | Task 7.3 | [ ] |
| DELETE | `/api/cart/coupon` | Task 7.3 | [ ] |

### `/api/wishlist`
| Method | Route | Task | Done |
|--------|-------|------|------|
| GET | `/api/wishlist` | Task 4.3 | [ ] |
| POST | `/api/wishlist` | Task 4.3 | [ ] |
| DELETE | `/api/wishlist/:productId` | Task 4.3 | [ ] |
| POST | `/api/wishlist/:productId/move-to-cart` | Task 4.3 | [ ] |

### `/api/orders`
| Method | Route | Task | Done |
|--------|-------|------|------|
| GET | `/api/orders` | Task 5.5 | [ ] |
| GET | `/api/orders/:id` | Task 5.5 | [ ] |
| POST | `/api/orders` | Task 5.3 | [ ] |

### `/api/reviews`
| Method | Route | Task | Done |
|--------|-------|------|------|
| POST | `/api/reviews` | Task 8.2 | [ ] |

### `/api/coupons`
| Method | Route | Task | Done |
|--------|-------|------|------|
| — | Validated via cart apply endpoint | Task 7.3 | [ ] |

### `/api/analytics`
| Method | Route | Task | Done |
|--------|-------|------|------|
| GET | `/api/analytics/overview` | Task 9.2 | [ ] |
| GET | `/api/analytics/revenue` | Task 9.2 | [ ] |

### `/api/admin`
| Method | Route | Task | Done |
|--------|-------|------|------|
| GET/POST/PATCH/DELETE | `/api/admin/categories` | Task 3.4 | [ ] |
| GET/POST/PATCH/DELETE | `/api/admin/subcategories` | Task 3.4 | [ ] |
| GET/POST/PATCH/DELETE | `/api/admin/products` | Task 3.5 | [ ] |
| GET/PATCH | `/api/admin/orders` | Task 5.6 | [ ] |
| GET | `/api/admin/customers` | Task 6.2 | [ ] |
| GET | `/api/admin/inventory` | Task 6.3 | [ ] |
| GET/POST/PATCH/DELETE | `/api/admin/coupons` | Task 7.1 | [ ] |
| GET/POST/PATCH/DELETE | `/api/admin/discounts` | Task 7.2 | [ ] |
| GET/PATCH | `/api/admin/reviews` | Task 8.2 | [ ] |
| POST | `/api/admin/questions/:id/answer` | Task 8.3 | [ ] |
| GET | `/api/admin/newsletter-requests` | Task 8.4 | [ ] |

### Utility
| Method | Route | Task | Done |
|--------|-------|------|------|
| GET | `/api/health` | Task 1.4 | [ ] |
| POST | `/api/newsletter` | Task 8.4 | [ ] |

---

## Appendix D: Quick Reference — Task Order Summary

| Phase | Tasks | Focus |
|-------|-------|-------|
| 0 | 0.1 – 0.4 | GitHub, env files, local dev, Supabase/Google OAuth setup |
| 1 | 1.1 – 1.4 | Frontend tooling, design system, routing, backend foundation |
| 2 | 2.1 – 2.6 | Database profiles, auth, role guards, admin seed |
| 3 | 3.1 – 3.9 | Categories, products, storage, listing, detail, search, home |
| 4 | 4.1 – 4.4 | Cart, wishlist, product comparison |
| 5 | 5.1 – 5.6 | Addresses, orders, checkout, invoices, tracking |
| 6 | 6.1 – 6.3 | Admin dashboard, customers, inventory |
| 7 | 7.1 – 7.3 | Coupons, discounts, cart coupon apply |
| 8 | 8.1 – 8.4 | Reviews, Q&A, newsletter |
| 9 | 9.1 – 9.3 | Analytics, notifications |
| 10 | 10.1 – 10.5 | Render deploy, Vercel deploy, production config, testing, polish |

**Total: 40 tasks across 11 phases.**

Start with **Prerequisites**, then **Task 0.1**, and proceed sequentially.
