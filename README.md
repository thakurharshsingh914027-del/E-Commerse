# AI Product Recommendation E-Commerce Platform

Full-stack MERN e-commerce application with a Python ML recommendation service and automatic backend fallback ranking when the ML service is offline.

**Live Demo:** [spontaneous-monstera-a35c65.netlify.app](https://spontaneous-monstera-a35c65.netlify.app)

---

## Architecture

```mermaid
flowchart LR
  FE["React + Vite Frontend\n(Tailwind CSS, Axios, React Router)"] -->|"REST API (JWT)"| BE["Node.js + Express Backend\n(Mongoose, Zod, Multer, Cloudinary)"]
  BE --> DB[("MongoDB")]
  BE -->|"Primary: HTTP /recommend/*"| ML["Python ML Service\n(Flask, Pandas, Scikit-learn)"]
  BE -.->|"Fallback if ML offline"| FB["In-Process Fallback Ranking\n(Express Recommendation Controller)"]
  BE -->|"Payments"| PAY["Razorpay / Stripe"]
```

---

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, Axios, React Router DOM, React Hot Toast, React Icons
- **Backend:** Node.js, Express.js, MongoDB, Mongoose, JWT, Bcryptjs, Zod, Cloudinary, Multer, Razorpay, Stripe
- **ML Service:** Python, Flask, Pandas, Scikit-learn

---

## Features

- User registration, login, and JWT-protected routes
- Product listing, search, category discovery, filters, detail pages, and ratings
- Shopping cart management, checkout flow, and order history
- User behavior tracking (views, likes, cart additions, purchases)
- Recommendation feeds:
  - Recommended For You
  - Similar Products
  - Trending Products
  - Frequently Bought Together
- Admin & vendor workflows for managing products, users, and recommendation logs
- Automatic Express fallback logic when the Python ML service is unavailable

---

## Project Structure

```text
E-Commerse/
├── frontend/       # React + Vite storefront (entry: frontend/src/main.jsx)
├── backend/        # Express + Mongoose API (entry: backend/server.js)
├── ml-service/     # Python Flask recommendation engine
├── netlify.toml    # Netlify deployment configuration
└── README.md
```

---

## Environment Variables

Create `backend/.env` before starting the API:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/ai_product_recommender
JWT_SECRET=your_jwt_secret
ML_SERVICE_URL=http://127.0.0.1:8000
```

*(Configure optional payment/media/AI keys such as Cloudinary, Razorpay, or Stripe in `backend/.env` as needed by your local setup.)*

---

## Local Setup

### 1. Backend

```bash
cd backend
npm install
npm run seed
npm run dev
```

Available backend scripts: `start`, `dev`, `seed`, `seed-ai-products`, `create-admin`, `create-vendor`.

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on `http://localhost:5173`. Available scripts: `dev`, `build`, `preview`.

### 3. ML Service (Optional)

```bash
cd ml-service
pip install -r requirements.txt
python app.py
```

ML service runs on `http://127.0.0.1:8000`. If offline, the backend falls back to local ranking.

---

## API Summary

### Auth
- `POST /api/auth/register` — Register user
- `POST /api/auth/login` — Authenticate user & issue JWT
- `GET /api/auth/me` — Fetch authenticated profile

### Products
- `GET /api/products` — List products
- `GET /api/products/:id` — Get product details
- `POST /api/products` — Create product
- `PUT /api/products/:id` — Update product
- `DELETE /api/products/:id` — Delete product

### Cart & Orders
- `GET /api/cart` · `POST /api/cart` · `PUT /api/cart/:productId` · `DELETE /api/cart/:productId`
- `POST /api/orders` · `GET /api/orders/my-orders`

### Recommendations & ML Service
- `POST /api/recommendations/activity`
- `GET /api/recommendations/user/:userId`
- `GET /api/recommendations/similar/:productId`
- `GET /api/recommendations/trending`
- `GET /api/recommendations/frequently-bought-together/:productId`
- ML Service endpoints: `GET /health`, `POST /recommend/user`, `POST /recommend/similar`, `POST /recommend/trending`
