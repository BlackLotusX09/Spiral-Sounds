# 🎵 SpiralSounds

An online classic vinyl record store. Browse products by genre, manage your cart, and handle user accounts — all backed by a lightweight Node.js/Express API and SQLite database.

---

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Runtime    | Node.js (ES Modules)                |
| Framework  | Express.js                          |
| Database   | SQLite (via `sqlite` + `sqlite3`)   |
| Auth       | Session-based (`express-session`)   |
| Security   | `bcryptjs` (password hashing), `validator` (input validation) |

---

## Project Structure

```
SpiralSounds/
├── server.js           # Entry point — sets up Express, sessions, and routes
├── database.db         # SQLite database file
├── db/
│   └── db.js           # Database connection helper
├── routes/
│   ├── auth.js         # Auth routes (register, login, logout)
│   ├── cart.js         # Cart routes (protected)
│   ├── me.js           # Current user route
│   └── products.js     # Product/genre routes
├── controllers/
│   ├── authController.js     # Registration, login, logout logic
│   ├── cartController.js     # Cart CRUD logic
│   ├── meController.js       # Current user info
│   └── productsController.js # Product listing and genre filtering
├── middleware/
│   └── requireAuth.js  # Session-based auth guard
└── public/             # Static frontend (HTML, CSS, JS)
    ├── index.html
    ├── login.html
    ├── signup.html
    └── cart.html
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later

### Installation

```bash
# Clone the repository
git clone <repo-url>
cd SpiralSounds

# Install dependencies
npm install
```

### Running the Server

```bash
npm start
```

The server starts at **http://localhost:8000**

> For development with auto-restart on file changes:
> ```bash
> node --watch server.js
> ```

---

## API Reference

### Auth — `/api/auth`

| Method | Endpoint            | Auth Required | Description             |
|--------|---------------------|---------------|-------------------------|
| POST   | `/register`         | No            | Create a new account    |
| POST   | `/login`            | No            | Log in to an account    |
| GET    | `/logout`           | No            | Destroy the session     |
| GET    | `/me`               | Yes           | Get current user info   |

**Register / Login body:**
```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "username": "janedoe",
  "password": "secret123"
}
```

> Usernames must be 1–20 characters using letters, numbers, `_`, or `-`.

---

### Products — `/api/products`

| Method | Endpoint    | Auth Required | Description                        |
|--------|-------------|---------------|------------------------------------|
| GET    | `/`         | No            | List all products (filter by genre via `?genre=`) |
| GET    | `/genres`   | No            | List all available genres          |

---

### Cart — `/api/cart`

All cart endpoints require an active session (login first).

| Method | Endpoint        | Auth Required | Description                  |
|--------|-----------------|---------------|------------------------------|
| POST   | `/add`          | Yes           | Add a product to the cart    |
| GET    | `/`             | Yes           | Get all items in the cart    |
| GET    | `/cart-count`   | Yes           | Get total item count         |
| DELETE | `/:itemId`      | Yes           | Remove a specific cart item  |
| DELETE | `/all`          | Yes           | Clear the entire cart        |

**Add to cart body:**
```json
{ "productId": 3 }
```

---

## Environment Variables

| Variable                | Default                  | Description                  |
|-------------------------|--------------------------|------------------------------|
| `SPIRAL_SESSION_SECRET` | `jellyfish-baskingshark` | Secret key for session signing |

Set it in your shell before starting:
```bash
export SPIRAL_SESSION_SECRET=your-secret-here
npm start
```

---

## License

ISC — © Tom Chant
