# 🏺 Shristri Pottery

**A handcrafted pottery e-commerce storefront built with HTML, CSS, and JavaScript.**

Shristri Pottery is a responsive front-end e-commerce website that showcases artisanal ceramic products and provides a complete shopping experience, including product browsing, wishlist management, cart functionality, checkout flow, OTP-based authentication, order tracking, and customer engagement features.

---

# 📖 Overview

Shristri Pottery is a static e-commerce website designed to simulate a real online pottery store without requiring a backend server or database.

The project demonstrates:

- Modern e-commerce UI/UX design
- Client-side state management
- Authentication flow simulation
- Product catalog management
- Responsive web development
- Third-party service integration

All application data such as cart items, wishlist products, theme preferences, and user sessions are stored using **localStorage**.

---

# ✨ Features

## 🏠 Homepage

- Hero banner section
- Featured product showcase
- Promotional marquee
- Category highlights

## 🛍️ Product Catalog

- Product listing grid
- Product filtering
- Product sorting
- Responsive layout

## 🔍 Product Details

- Product image gallery
- Product descriptions
- Care instructions
- Shipping information
- Customer reviews

## ❤️ Wishlist

- Add products to wishlist
- Remove products from wishlist
- Move wishlist items to cart

## 🛒 Shopping Cart

- Add and remove products
- Quantity modification
- Coupon code support
- Order summary calculation

## 💳 Checkout Experience

- Multi-step checkout process
- Shipping information
- Payment details
- Order review

## 🔐 Authentication

- User registration
- Login page
- OTP verification flow
- Simulated client-side authentication

## 👤 User Profile

- Account details
- User information
- Order history display

## 📦 Order Tracking

- Order timeline
- Status updates
- Order details view

## 📩 Contact & Communication

- Contact form integration
- FAQ section
- Email notifications via EmailJS
- Form submission using Formspree

## 🌙 Dark Mode

- Light/Dark theme toggle
- Theme persistence using localStorage

## 📱 Responsive Design

- Mobile-friendly layout
- Tablet support
- Desktop optimization

---

# 🛠️ Technology Stack

### Frontend

- HTML5
- CSS3
- JavaScript (Vanilla JS)

### Storage

- localStorage

### External Services

- EmailJS
- Formspree

### Media

- Images (AVIF, JPEG, PNG)
- Videos (MP4)

---

# 📂 Project Structure

```text
shristri-pottery/
│
├── index.html
├── about.html
├── catalog.html
├── product.html
├── cart.html
├── checkout.html
├── wishlist.html
├── login.html
├── signup.html
├── otp.html
├── profile.html
├── order-details.html
├── success.html
├── contact.html
├── emailjs.html
├── 404.html
│
├── IMAGES/
│   ├── logo.jpeg
│   ├── mini/
│   └── CLAYSTATION GLAZES/
│
├── video/
│   ├── making.mp4
│   ├── making2.mp4
│   ├── display.mp4
│   └── bull.mp4
│
├── .gitignore
├── README.md
└── LICENSE
```

---

# 📄 Pages Overview

| Page | Description |
|--------|------------|
| Home | Featured products and promotions |
| About | Brand story and pottery journey |
| Catalog | Browse all products |
| Product | Individual product details |
| Cart | Shopping cart management |
| Checkout | Multi-step checkout process |
| Wishlist | Saved products |
| Login | User login page |
| Signup | User registration |
| OTP | Verification page |
| Profile | User account page |
| Order Details | Order tracking page |
| Success | Order confirmation page |
| Contact | Contact form and FAQ |
| EmailJS | Email notification integration |
| 404 | Custom error page |

---

# 🚀 Getting Started

## Option 1: Open Directly

Open the homepage in your browser:

```text
index.html
```

---

## Option 2: Run Using Python

```bash
python -m http.server 8000
```

Visit:

```text
http://localhost:8000
```

---

## Option 3: Using VS Code

1. Install the **Live Server** extension.
2. Right-click `index.html`.
3. Select **Open with Live Server**.

---

# 💾 Data Management

This project uses browser storage to simulate application behavior.

### Cart Data

Stored in:

```text
localStorage
```

### Wishlist Data

Stored in:

```text
localStorage
```

### User Session

Stored locally after login and OTP verification.

### Theme Preference

Saved and restored automatically across browser sessions.

---

# 🎨 Design & Theming

The website follows a handcrafted pottery-inspired visual identity:

- Warm earthy colors
- Minimalistic layouts
- Elegant typography
- Dark mode support
- Smooth user interactions

Theme settings are automatically persisted using localStorage.

---

# 🖼️ Assets

### Images

Located inside:

```text
IMAGES/
```

Includes:

- Product photos
- Promotional banners
- Social media images
- Glaze references
- Brand assets

### Videos

Located inside:

```text
video/
```

Includes:

- Pottery-making process
- Product showcase videos
- Studio visuals

---

# ⚠️ Known Limitations

- No backend server
- No real payment gateway
- No database integration
- Authentication is simulated
- OTP verification is demo-only
- Orders are not permanently stored
- Product data is manually managed in JavaScript

---

# 📄 License

This project is licensed under the MIT License.

See the `LICENSE` file for more details.

---

## 🌟 Project Highlights

✅ Responsive E-Commerce Website

✅ OTP Authentication Flow

✅ Wishlist & Cart Management

✅ Multi-Step Checkout

✅ Dark Mode Support

✅ Contact Form Integration

✅ Email Notification Support

✅ Fully Static Deployment Ready

✅ Built Using Pure HTML, CSS & JavaScript