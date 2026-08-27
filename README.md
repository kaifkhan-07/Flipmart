# SmartStore - Mini E-Commerce with Admin Panel

A full-stack e-commerce application with user frontend and admin dashboard.

## Tech Stack

- **Frontend**: HTML, CSS, JavaScript
- **Backend**: Node.js + Express
- **Database**: JSON files (simple, no setup required)

## Project Structure

```
smartstore/
├── public/              # User Frontend
│   ├── index.html       # Home page with product listing
│   ├── style.css        # Styles
│   └── script.js        # Frontend logic
│
├── admin/               # Admin Panel
│   ├── dashboard.html   # Admin dashboard
│   └── admin.js         # Admin logic
│
├── backend/             # Backend Server
│   ├── server.js        # Main server file
│   ├── routes/
│   │   ├── product.js   # Product API routes
│   │   ├── user.js      # User API routes
│   │   ├── order.js     # Order API routes
│   │   └── admin.js     # Admin API routes
│   └── data/            # JSON database files
│       ├── products.json
│       ├── users.json
│       ├── orders.json
│       └── settings.json
│
└── package.json
```

## Features

### User Website
- Product listing with search/filter
- Shopping cart with add/remove/update quantity
- User registration and login
- Checkout with Cash on Delivery
- Order placement

### Admin Panel
- Dashboard with stats (products, users, orders, revenue)
- Product management (add, edit, delete)
- User management (add, edit, delete)
- Order management (view, update status, delete)
- Site settings (website name, logo, currency)

## Getting Started

### Installation

```bash
npm install
```

### Run the Server

```bash
npm start
```

Server will start on `http://localhost:3000`

### Access Points

- **User Store**: http://localhost:3000
- **Admin Panel**: http://localhost:3000/admin/dashboard.html

### Default Admin Credentials
- Email: `admin@smartstore.com`
- Password: `admin123`

## API Endpoints

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Add product
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product

### Users
- `GET /api/users` - Get all users
- `POST /api/users/register` - Register new user
- `POST /api/users/login` - Login user
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

### Orders
- `GET /api/orders` - Get all orders
- `POST /api/orders` - Create order
- `PUT /api/orders/:id` - Update order status
- `DELETE /api/orders/:id` - Delete order

### Admin
- `GET /api/admin/stats` - Get dashboard stats
- `GET /api/admin/settings` - Get site settings
- `PUT /api/admin/settings` - Update site settings

## Future Upgrades

- MongoDB database integration
- Real payment gateway (Stripe/Razorpay)
- Product image upload
- Order tracking system
- Email notifications
- Advanced analytics
