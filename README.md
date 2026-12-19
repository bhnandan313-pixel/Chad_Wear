# Chad Era â€” Luxury Streetwear Store

`Chad_Wear` hosts **CHAD ERA** ("Define Your Own Era"), a luxury streetwear e-commerce experience: editorial home page with hero, bestsellers, new arrivals and collections, a working cart drawer, search modal â€” and a full admin dashboard for products, orders, and customers.

> ðŸ“Œ The actual app lives in the **`CHAD-ERA/`** subfolder.

## âœ¨ Features

- Storefront: hero, featured/new arrivals, bestsellers, brand story, editorial banners, newsletter
- Cart drawer & cart items with quantity controls
- Search modal, mobile menu, announcement bar
- Admin: dashboard, products (+ add product), orders, customers

## ðŸ› ï¸ Tech Stack

- React 18 + Vite
- Tailwind CSS, Framer Motion, Lucide icons

## ðŸš€ Setup Guide

### Prerequisites

- Node.js 18+

### Run locally

```powershell
git clone https://github.com/bhnandan313-pixel/Chad_Wear.git
cd Chad_Wear\CHAD-ERA
npm install
npm run dev
```

Open the printed local URL (usually `http://localhost:5173`).

### Production build

```powershell
npm run build
npm run preview
```

## ðŸ“ Project Structure

```
CHAD-ERA/
â”œâ”€â”€ src/
â”‚   â”œâ”€â”€ components/home/       # Hero, Bestsellers, NewArrivals, BrandStory...
â”‚   â”œâ”€â”€ components/cart/       # CartDrawer, CartItem, CartSummary
â”‚   â”œâ”€â”€ components/layout/     # Navbar, Footer, MobileMenu, AnnouncementBar
â”‚   â”œâ”€â”€ components/common/     # Button, Modal, SearchModal, Loader...
â”‚   â””â”€â”€ admin/                 # Dashboard, Products, AddProduct, Orders, Customers
â”œâ”€â”€ public/assets/brand/       # Chad Era logos
â””â”€â”€ public/hero/               # Hero imagery
```

---

*Made by [Nandan B H](https://github.com/bhnandan313-pixel)*
