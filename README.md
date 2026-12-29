# E-Mall

A full-stack clothing shop: a React storefront with an admin area, and an Express and MongoDB API.

## Features

- Products with filters, sorting, search, best sellers and new arrivals
- Cart for guests and customers, merged on login
- Checkout with PayPal and an order history
- Admin area for products, orders and users
- Image upload to Cloudinary
- Newsletter sign-up

## Stack

- **Frontend:** React 19, Vite, Redux Toolkit, React Router, Tailwind CSS 3, PayPal
- **Backend:** Express, Mongoose, JWT, Multer, Cloudinary

## Run it locally

You need Node.js 24 (see `.nvmrc`) and a MongoDB database.

```bash
git clone https://github.com/Ashutosh-Neupane/ecommerce.git
cd ecommerce

# API
cd backend
npm install
cp .env.example .env      # then fill in the values
npm run dev

# Web app, in a second terminal
cd frontend
npm install
cp .env.example .env
npm run dev
```

The web app runs on <http://localhost:5173> and the API on port 3000 unless `PORT` is set.

### Environment variables

| Where | Name | Purpose |
|---|---|---|
| `backend/.env` | `MONGO_URI` | MongoDB connection string |
| `backend/.env` | `JWT_SECRET` | Long random string used to sign tokens |
| `backend/.env` | `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `backend/.env` | `CLOUDINARY_API_KEY` | Cloudinary API key |
| `backend/.env` | `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `backend/.env` | `PORT` | API port, 3000 by default |
| `frontend/.env` | `VITE_BACKEND_URL` | Address of the API, for example `http://localhost:3000` |
| `frontend/.env` | `VITE_PAYPAL_CLIENT_ID` | PayPal client ID; use a sandbox one for development |

### Sample data

```bash
cd backend
npm run seed
```

> The seeder **deletes** every product, user and cart in the database before it adds the sample products and one admin. The admin login is written in `seeder.js`; change its password before you use the database for anything public.

## API

| Path | Purpose |
|---|---|
| `/api/users` | Register, log in, profile |
| `/api/products` | Catalogue |
| `/api/cart` | Cart |
| `/api/checkout` | Checkout and payment |
| `/api/orders` | A customer's orders |
| `/api/upload` | Image upload |
| `/api/subscribe` | Newsletter |
| `/api/admin/users`, `/products`, `/orders` | Admin only |
