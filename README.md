# S# ShopEase — Interactive Front-End Storefront

An interactive front-end e-commerce storefront built with **HTML**, **CSS**, and **Vanilla JavaScript**, featuring dynamic product rendering, live filtering, wishlist management, product details modal, and a persistent shopping cart via `localStorage`.

## Features

- **Dynamic Product Catalog**: Products are rendered dynamically from JavaScript with custom canvas-generated product illustrations (no external image network dependency).
- **Real-Time Search**: Filter products instantly by product name or category.
- **Category & Wishlist Filtering**: Filter by `All Categories`, `Men Fashion`, `Men Shoes`, `Women Accessories`, or `Electronics`, and toggle **Wishlist Only** view.
- **Price Sorting**: Sort products by featured order, price (`Low to High`), or price (`High to Low`).
- **Product Details Modal**: Click any product card image or title to inspect its category, price, description, and add it to the cart.
- **Shopping Cart Drawer**:
  - Add items, increment/decrement quantities, remove individual items, or clear the cart.
  - Automatic calculation of **Subtotal**, **Shipping** ($5 under $50, free at $50+), and **Total**.
  - Persists cart and wishlist state across page reloads using `localStorage`.

## How to Run Locally

1. Clone or download the repository.
2. Open `index.html` (or your main `.html` file) in any modern web browser, or run it through a local server such as VS Code Live Server.

## Project Structure

```text
.
├── index.html
└── README.md
