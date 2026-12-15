# Amazon Clone E-Commerce App (React + Vite + Node.js Backend)

## Overview

This is a full-stack e-commerce web application modeled after Amazon, demonstrating a complete online shopping workflow with:
- React + Vite frontend
- Node.js + Express + MongoDB backend
- Product search, filtering, cart management, multi-step checkout, and order tracking

The app allows users to browse products, search and filter by category, price, rating, and sort order, manage a persistent shopping cart, sign up or sign in via JWT authentication, complete a four-step checkout flow (Sign-In, Shipping, Payment, Place Order), and view order confirmation details.

---

## Key Design Decisions

### Frontend

1. **State Management**
   - React Context API paired with `useReducer` (`store.jsx` and `store-reducer.jsx`) manages global state for `userInfo`, `cartItems`, `shippingAddress`, and `paymentMethod`.
   - Cart items, user credentials, shipping details, and payment methods are persisted in `localStorage` (`getLocalStorageItems` in `utils.js`) across page reloads.
2. **API Communication & Custom Hooks**
   - Custom `useRequest` hook (`hooks/use-request.jsx`) wraps Axios GET requests with built-in `isLoading`, `error`, and `data` states.
   - Stock availability is verified against the backend (`/api/v1/products/token/:token`) before adding or incrementing items in the cart.
3. **Routing & Multi-Step Checkout**
   - React Router (`App.jsx`) handles navigation across catalog, search, product details, authentication, cart, checkout steps (`/shipping`, `/payment`, `/place-order`), and order summary (`/order/:id`).
   - Reusable `CheckoutSteps` component visually tracks user progress through the four checkout stages.
4. **Search, Filtering & Pagination**
   - `SearchPage` and `SearchBox` construct dynamic URL query strings (`getFilterUrl`, `buildSearchQuery`) for keyword search, category, price range, minimum star rating, sorting, and server-driven pagination.
5. **Component Structure**
   - Shared UI components (`Header`, `Footer`, `Loading`, `MessageBox`, `Rating`, `SearchBox`, `CheckoutSteps`, `Title`) under `components/shared`.
   - Domain-specific components under `components/home`, `components/product`, and `components/cart` encapsulate product cards, product descriptions, cart item controls, and checkout totals.
6. **Styling & Notifications**
   - Bootstrap 5 and React-Bootstrap (`bootstrap`, `react-bootstrap`, `react-router-bootstrap`) paired with Font Awesome icons and custom CSS (`index.css`).
   - `react-toastify` provides toast feedback for out-of-stock alerts and API errors.

### Backend

1. **Framework & Modular Architecture**
   - Built with Node.js, Express (ES Modules), and Mongoose following an MVC-style separation across `models`, `controllers`, `routers`, and `middleware`.
   - Startup database connection and server initialization are encapsulated in `run-server.middleware.js`.
2. **Database Models & Seeding**
   - Three Mongoose schemas (`User`, `Product`, `Order`) model users, catalog inventory/ratings, and itemized orders with shipping, payment, and delivery statuses.
   - `GET /api/v1/seed` populates the database with initial product catalog items and a default admin user from `data.js`.
3. **Authentication & Authorization**
   - Passwords are hashed with `bcrypt`, and JWTs are generated via `utils.js` (`generateToken`).
   - `isAuth` middleware (`auth.middleware.js`) validates `Bearer` tokens on protected order routes and attaches the decoded user payload to `req.user`.
4. **Endpoints**
   - **Seed:** `GET /api/v1/seed` — Resets and seeds sample products and users.
   - **Products:**
     - `GET /api/v1/products` — Returns all products.
     - `GET /api/v1/products/search` — Supports paginated filtering by `query`, `category`, `price` range, `rating`, and `order`.
     - `GET /api/v1/products/categories` — Returns distinct product categories.
     - `GET /api/v1/products/token/:token` — Fetches a single product by its unique token slug.
   - **Users:**
     - `POST /api/v1/users/signup` — Registers a new user and returns a JWT.
     - `POST /api/v1/users/signin` — Authenticates a user and returns a JWT.
   - **Orders (Protected):**
     - `POST /api/v1/orders` — Creates a new order for the authenticated user.
     - `GET /api/v1/orders/id/:id` — Retrieves order details by ID.
5. **Error Handling**
   - Centralized `CustomError` factory (`generateCustomError`) and `errorHandler` middleware (`error-handler.middleware.js`) alongside a 404 `notFoundHandler` ensure consistent HTTP error responses.

---

## How to Run

### Backend
Create a `.env` file in `Backend/` with `MONGO_CONNECTION`, `JWT_KEY`, `JWT_EXPIRES_IN`, and optionally `PORT` (defaults to `8080`).
```bash
cd Backend
npm install
npm run dev
```
API runs at `http://localhost:8080/api/v1`.  
*(Visit `http://localhost:8080/api/v1/seed` once to populate initial products and user data.)*

### Frontend
```bash
cd Frontend
npm install
npm run dev
```
Navigate to `http://localhost:5173`.

---

## Tech Stack

- **Frontend:** React 18, Vite, React Router v6, Bootstrap 5, React-Bootstrap, React-Toastify, React Helmet Async
- **State & API:** React Context + `useReducer`, Axios, Custom Hooks (`useRequest`)
- **Backend:** Node.js, Express, MongoDB, Mongoose
- **Auth & Security:** JSON Web Tokens (JWT), Bcrypt
````