# ModernShop

ModernShop is a full-stack shopping web application with a static frontend and an Express/MongoDB backend.

## Project Structure

- `backend/`
  - `server.js` - Express API server entry point
  - `package.json` - backend dependencies
  - `controllers/` - route controller logic
  - `models/` - MongoDB model helpers
  - `routes/` - Express route definitions
  - `middleware/` - authentication middleware
  - `utils/` - utility functions
- `frontend/`
  - `index.html` - homepage
  - `about.html` - about page
  - `sales.html` - sales page
  - `shop.html` - shopping page
  - `login.html` - login page
  - `register.html` - registration page
  - `profile.html` - profile page
  - `cart.html` - cart page
  - `index.css` - shared styles

## Features

- User registration and login with JWT authentication
- User profile retrieval and update
- Product inventory management
- Shopping cart add/update/remove operations
- Order placement with stock validation and cart clearing
- Static frontend pages for browsing, login, register, and shopping

## Backend Setup

### Requirements

- Node.js 18+ (recommended)
- MongoDB database

### Install dependencies

```bash
cd backend
npm install
```

### Environment variables

Create a `.env` file inside `backend/` with the following values:

```env
MONGO_URI=mongodb+srv://<user>:<pass>@cluster.example.com/modernshop_db
PORT=9000
```

The backend uses the `modernshop_db` database by default.

> Note: The JWT secret is currently hardcoded in `backend/middleware/auth.js` and `backend/models/UserModel.js` as `your_super_secret_key`. Update this value in both files before using the app in production.

### Run the server

```bash
cd backend
node server.js
```

The API server starts on `http://localhost:9000` (or the port set in `PORT`).

## API Endpoints

### User Authentication

- `POST /register`
  - Body: `{ firstName, lastName, email, phone, password, address, username }`
  - Registers a new user.

- `POST /login`
  - Body: `{ username, password }`
  - Returns a JWT token on success.

### User Profile

- `GET /profile`
  - Auth: `Authorization: Bearer <token>`
  - Returns the authenticated user's profile.

- `PUT /profile/update`
  - Auth: `Authorization: Bearer <token>`
  - Body: `{ email, phone, address, password }`
  - Updates user profile data.

- `GET /orders`
  - Auth: `Authorization: Bearer <token>`
  - Retrieves the authenticated user's orders.

### Shopping Cart

- `POST /cart/add`
  - Auth: `Authorization: Bearer <token>`
  - Body: `{ productId, quantity }`
  - Adds an item to the cart.

- `GET /cart/items`
  - Auth: `Authorization: Bearer <token>`
  - Returns cart items.

- `PATCH /cart/update`
  - Auth: `Authorization: Bearer <token>`
  - Body: `{ productId, quantityDelta }`
  - Updates quantity or removes item when quantity reaches 0.

- `DELETE /cart/remove`
  - Auth: `Authorization: Bearer <token>`
  - Body: `{ productId }`
  - Removes a cart item.

### Inventory

- `POST /inventory/add`
  - Body: `{ name, price, stock, category, description, sku, imageUrl }`
  - Adds a new inventory item.

- `GET /inventory/all`
  - Returns all inventory products.

- `PUT /inventory/update/:productId`
  - Body: product fields to update
  - Updates inventory item data.

### Orders

- `POST /order/place`
  - Auth: `Authorization: Bearer <token>`
  - Places an order using the authenticated user's cart.

## MongoDB Collections

- `customer_data`
- `product_data`
- `carts`
- `orders_data`

## Frontend

The `frontend/` folder contains static pages and styling. You can open them directly in the browser or serve them with a static file server.

## Notes

- CORS is enabled on the backend.
- The backend expects JSON payloads.
- The backend uses MongoDB ObjectIds for user, product, and cart references.

## Recommended Improvements

- Move the JWT secret to environment variables.
- Add `npm start` and `npm run dev` scripts to `backend/package.json`.
- Add frontend API integration and routing.
- Add form validation and error handling on the UI.
