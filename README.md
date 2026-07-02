# ShopEZ README

```markdown
# ⚡ ShopEZ — Premium Futuristic E-Commerce Platform

<div align="center">

![ShopEZ Banner](https://images.unsplash.com/photo-1557821552-17105176677c?w=1200&h=400&fit=crop)

[![React](https://img.shields.io/badge/React-18.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-18.0-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-6.0-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://mongodb.com/)
[![Express](https://img.shields.io/badge/Express-4.18-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)

**A billion-dollar looking Gen-Z shopping experience built with the MERN stack.**

[Live Demo](#) · [Report Bug](#) · [Request Feature](#)

</div>

---

## ✨ Features

### 🛍️ Shopping Experience
- 🔥 Premium futuristic UI with glassmorphism design
- ⚡ Lightning-fast product browsing across 6 categories
- 🔍 Real-time product search and filtering
- 💜 Wishlist / save for later
- 🛒 Persistent cart with localStorage
- 📦 Multi-step checkout flow
- 💳 Order summary with tax and shipping calculation

### 👤 Authentication
- ✅ Sign up with full profile details
- ✅ Login with email and password
- ✅ Social login (Google, Apple, Github)
- ✅ JWT-based authentication
- ✅ Works offline with local storage fallback
- ✅ Admin role support

### 🎨 Design System
- 🌑 Deep dark background (#050816)
- 💜 Purple accent (#7C3AED, #A855F7)
- 🔵 Cyan glow (#00E5FF)
- 🟢 Green highlights (#14F195)
- ✨ Glassmorphism cards
- 🌟 Neon glow effects
- 📱 Fully responsive (mobile → ultrawide)

### 🛠️ Admin Dashboard
- 📊 Revenue analytics overview
- 📦 Full product CRUD (Add / Edit / Delete)
- 👥 User management
- 📋 Order tracking
- 📈 Category performance stats

---

## 🖥️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18, React Router v6 |
| **Styling** | Custom CSS, Glassmorphism |
| **Icons** | Lucide React |
| **Fonts** | Space Grotesk, Outfit, Inter |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB, Mongoose |
| **Auth** | JWT, bcryptjs |
| **State** | React Context API |

---

## 📁 Project Structure

```
ShopEZ/
│
├── client/                          # React Frontend
│   └── src/
│       ├── components/
│       │   ├── Navbar.jsx           # Sticky glassmorphism navbar
│       │   ├── Sidebar.jsx          # Mobile slide menu
│       │   ├── ProductCard.jsx      # Premium product card
│       │   ├── HeroBanner.jsx       # Animated hero section
│       │   ├── Cart.jsx             # Cart component
│       │   └── Footer.jsx           # Footer with newsletter
│       │
│       ├── context/
│       │   ├── AuthContext.jsx      # Auth state + API/local fallback
│       │   ├── CartContext.jsx      # Cart with localStorage persist
│       │   └── ProductContext.jsx   # Products + search + filters
│       │
│       ├── data/
│       │   └── products.js          # 38 local products (6 categories)
│       │
│       └── pages/
│           ├── Home.jsx             # Hero + sections + reviews
│           ├── ProductDetails.jsx   # Single product with tabs
│           ├── Cart.jsx             # Cart page
│           ├── Checkout.jsx         # 3-step checkout
│           ├── Login.jsx            # Auth with social login
│           ├── Signup.jsx           # Full registration form
│           ├── UserProfile.jsx      # Profile + orders + settings
│           ├── CategoryPage.jsx     # Filtered product listing
│           └── AdminDashboard.jsx   # Admin panel
│
└── server/                          # Node.js Backend
    ├── controllers/
    │   ├── authController.js        # Login, signup, profile
    │   ├── productController.js     # CRUD + search + reviews
    │   ├── orderController.js       # Order management
    │   └── adminController.js       # Admin stats + user mgmt
    │
    ├── middleware/
    │   ├── auth.js                  # JWT protect middleware
    │   └── roleCheck.js             # Admin role check
    │
    ├── models/
    │   ├── User.js                  # User schema
    │   ├── Product.js               # Product + reviews schema
    │   ├── Order.js                 # Order schema
    │   └── Cart.js                  # Cart schema
    │
    ├── routes/
    │   ├── authRoutes.js
    │   ├── productRoutes.js
    │   ├── orderRoutes.js
    │   └── adminRoutes.js
    │
    └── server.js                    # Express entry point
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:
- [Node.js](https://nodejs.org/) v18+
- [MongoDB](https://mongodb.com/) (local or Atlas)
- [Git](https://git-scm.com/)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/YOURUSERNAME/ShopEZ.git
cd ShopEZ
```

**2. Install Frontend Dependencies**

```bash
cd client
npm install
```

**3. Install Backend Dependencies**

```bash
cd ../server
npm install
```

**4. Set up Environment Variables**

Create a `.env` file inside the `server/` folder:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/shopez
JWT_SECRET=shopez_super_secret_jwt_key_2024
JWT_EXPIRE=30d
NODE_ENV=development
CLIENT_URL=http://localhost:3000
```

**5. Run the Application**

Open two terminals:

```bash
# Terminal 1 — Backend
cd server
npm run dev
```

```bash
# Terminal 2 — Frontend
cd client
npm start
```

**6. Open in Browser**

```
http://localhost:3000
```

---

## 🔑 Demo Accounts

### Regular User
> Sign up with any email and password on the `/signup` page.

### Admin Access
After signing up, open browser console and run:

```js
const users = JSON.parse(localStorage.getItem("shopez_users_registry") || "[]");
users[0].isAdmin = true;
localStorage.setItem("shopez_users_registry", JSON.stringify(users));
```

Then log out and log back in — you'll have full admin access.

---

## 📸 Screenshots

### 🏠 Home Page
> Animated hero banner, category grid, featured products, flash sale banner, reviews section

### 🛒 Product Cards
> Glassmorphism cards with hover zoom, wishlist, ratings, discount badges

### 🔐 Auth Pages
> Split-screen login/signup with social login buttons and password strength meter

### 👑 Admin Dashboard
> Analytics overview, product table with add/edit/delete, category performance

---

## 🛍️ Product Categories

| Category | Products | Description |
|----------|---------|-------------|
| ⚡ Electronics | 10 | Apple, Samsung, Sony, DJI, GoPro |
| 👗 Clothing | 10 | Nike, Adidas, Gucci, Rolex, Levi's |
| 📚 Books | 5 | Bestsellers and business classics |
| 🏠 Home | 5 | Dyson, Nespresso, Philips, IKEA |
| 🏋️ Sports | 5 | Peloton, Lululemon, Garmin, Wilson |
| ✨ Beauty | 3 | Dyson Airwrap, Charlotte Tilbury |

---

## 🌐 API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Create new account |
| POST | `/api/auth/login` | Login user |
| GET | `/api/auth/me` | Get current user |
| PUT | `/api/auth/profile` | Update profile |

### Products
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | Get all products |
| GET | `/api/products/:id` | Get single product |
| POST | `/api/products` | Create product (Admin) |
| PUT | `/api/products/:id` | Update product (Admin) |
| DELETE | `/api/products/:id` | Delete product (Admin) |

### Orders
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/orders` | Create order |
| GET | `/api/orders/myorders` | Get my orders |
| GET | `/api/orders/:id` | Get order by ID |

### Admin
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/admin/stats` | Dashboard statistics |
| GET | `/api/admin/users` | Get all users |
| PUT | `/api/admin/users/:id` | Update user |
| DELETE | `/api/admin/users/:id` | Delete user |

---

## 🎨 Design Tokens

```css
/* Backgrounds */
--bg-primary:   #050816
--bg-secondary: #0A0F1C
--bg-tertiary:  #0F172A

/* Accents */
--purple:       #7C3AED
--purple-light: #A855F7
--cyan:         #00E5FF
--green:        #14F195

/* Fonts */
--font-display: 'Space Grotesk'
--font-body:    'Inter'
--font-product: 'Outfit'
```

---

## 📦 Dependencies

### Frontend
```json
{
  "react": "^18.0.0",
  "react-router-dom": "^6.0.0",
  "lucide-react": "^0.400.0"
}
```

### Backend
```json
{
  "express": "^4.18.2",
  "mongoose": "^8.0.3",
  "jsonwebtoken": "^9.0.2",
  "bcryptjs": "^2.4.3",
  "cors": "^2.8.5",
  "dotenv": "^16.3.1"
}
```

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch — `git checkout -b feature/AmazingFeature`
3. Commit your changes — `git commit -m 'Add AmazingFeature'`
4. Push to the branch — `git push origin feature/AmazingFeature`
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License.

---

## 👩‍💻 Author

Built with 💜 by Darshini Deetya

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YDarshini-Tech0402)

---

<div align="center">

**⭐ Star this repo if you found it helpful!**

*ShopEZ — Where Premium Meets Futuristic*

</div>

