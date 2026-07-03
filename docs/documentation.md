# Shoes Store Documentation

## Project Overview

Shoes Store is a full-stack e-commerce platform for footwear with
customer and administrator experiences. The project is intended as a
learning-focused but production-inspired implementation.

## Technology Stack

### Frontend

-   React
-   Vite
-   Responsive design for desktop, tablet, and mobile
-   Hosted on Vercel

### Backend

-   Node.js runtime
-   Express.js API server
-   Hosted on Render

### Database

-   PostgreSQL database hosted on Supabase

### Storage

-   Supabase Storage for product images, profile images, generated bills
    and assets.

## High Level Architecture

Customer Browser -\> React Frontend -\> Express API -\> PostgreSQL
Database -\> Supabase Storage

## Authentication

-   Google login
-   Protected checkout
-   Guest browsing allowed
-   Role based access:
    -   customer
    -   admin

## User Features

-   Register/login with Google
-   Profile creation
-   Name
-   Username
-   Email
-   Phone number
-   Location
-   Optional profile picture
-   Edit profile
-   Saved address
-   Order history
-   Wishlist
-   Product reviews and ratings
-   Product comparison
-   Newsletter and product requests

## Product Features

-   Product listing page
-   Product details page
-   Multiple images
-   Similar products
-   Variants:
    -   size
    -   color
    -   edition
-   Categories and subcategories
-   Search
-   Filters:
    -   price range
    -   popularity
    -   newest
    -   rating
    -   category
    -   subcategory
-   Cart
-   Coupons
-   Discounts

## Ordering Workflow

1.  User adds items to cart.
2.  User proceeds to checkout.
3.  User confirms delivery information.
4.  Bill image is generated.
5.  Order record is created.
6.  Inventory is updated automatically.
7.  Admin receives order notification.
8.  Customer receives confirmation message and support contact details.

## Admin Features

-   Dashboard
-   Revenue analytics
-   Profit analytics
-   Sales analytics
-   Product analytics
-   Inventory management
-   Order management
-   Coupon management
-   Discount management
-   User management
-   Product CRUD operations
-   Stock alerts
-   Low stock alerts
-   Out of stock alerts
-   Customer review moderation
-   Newsletter request management

## Suggested Database Tables

-   users
-   profiles
-   products
-   product_images
-   product_variants
-   categories
-   subcategories
-   carts
-   cart_items
-   orders
-   order_items
-   coupons
-   discounts
-   reviews
-   comments
-   qa_entries
-   newsletter_requests
-   analytics_snapshots

## Development Workflow

1.  Build locally.
2.  Commit to GitHub.
3.  Deploy frontend to Vercel.
4.  Deploy backend to Render.
5.  Connect backend to Supabase.
6.  Connect storage to Supabase Storage.

## Implementation Roadmap

Phase 1: - Authentication - Database setup - Product model

Phase 2: - Product pages - Cart - Checkout

Phase 3: - Admin dashboard - Analytics - Coupons

Phase 4: - Reviews - Product comparison - Newsletter

Phase 5: - Optimization - Deployment - Testing
