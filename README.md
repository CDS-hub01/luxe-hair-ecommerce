# LUXE Hair — E-Commerce Website

A responsive, multi-page hair e-commerce frontend built with **HTML5, CSS3, and vanilla JavaScript**. LUXE Hair demonstrates how core frontend technologies can be used to build an interactive shopping experience, from browsing products to managing a simulated checkout flow.

This project was built to practise JavaScript, DOM manipulation, browser storage, form validation, and modular frontend development.

## Project Overview

LUXE Hair is a hair-product storefront concept featuring product discovery, shopping cart functionality, customer account flows, and a browser-based admin dashboard.

The application runs entirely in the browser. It does not currently use a backend, database, or real payment gateway.

## Features

### Storefront
- Responsive, multi-page website layout.
- Product catalogue with search, category filtering, price filtering, and sorting.
- Individual product detail pages.
- Product stock indicators and related product recommendations.
- Dark mode with a saved theme preference.
- Mobile navigation with an interactive hamburger menu.

### Shopping Cart
- Add products to the cart.
- Increase or decrease product quantities.
- Remove products from the cart.
- Automatically calculate item subtotals and cart totals.
- Preserve cart data using browser local storage.

### Checkout Experience
- Shipping information form with input validation.
- Payment method selection interface.
- Dynamic payment-method fields.
- Order summary and review step.
- Simulated order confirmation with a generated order reference.

**Note:** Checkout is a frontend demonstration. No actual payment is processed.

### Customer Account Interface
- Customer registration and login interfaces.
- Basic form validation.
- Login-required checkout flow.
- Customer order history page.

### Admin Dashboard
- Browser-based admin access screen.
- Overview of stored orders, messages, revenue, and products.
- View and manage demo orders.
- Mark orders and messages as handled.
- Delete stored orders, messages, and custom products.
- Add products with image upload and preview.
- Reply to customers through the device's default email application.

## Technologies Used

- **HTML5** — page structure and semantic markup.
- **CSS3** — responsive layouts, styling, Flexbox, CSS Grid, and custom properties.
- **JavaScript (ES6+)** — DOM manipulation, event handling, array methods, and modular JavaScript.
- **localStorage** — browser-based storage for demo application data.
- **sessionStorage** — temporary browser session data.
- **FileReader API** — reading uploaded product images for previews and demo storage.
- **Font Awesome** — interface icons.

## Project Structure

```text
luxe-hair-ecommerce/
│
├── index.html
├── shop.html
├── product.html
├── cart.html
├── checkout.html
├── about.html
├── login.html
├── register.html
├── my-orders.html
├── admin.html
│
├── css/
│   └── Page-specific stylesheets
│
├── js/
│   ├── script.js
│   ├── products.js
│   ├── product-store.js
│   └── Page-specific JavaScript modules
│
└── README.md
```

## Getting Started

You can run this project locally without installing a framework or build tool.

1. Clone the repository:

   ```bash
   git clone https://github.com/CDS-hub01/luxe-hair-ecommerce.git
   ```

2. Open the project folder in your code editor.

3. Run the project using a local development server, such as the **Live Server** extension in Visual Studio Code.

4. Open `index.html` through the local server.

A local server is recommended because the project uses JavaScript ES modules.

## Demo Usage

- Visit the home page and browse the product catalogue.
- Use the search, filtering, and sorting controls.
- Open a product page and add an item to your cart.
- Update quantities or remove items from the cart.
- Continue to checkout and explore the order review flow.
- Create a demo customer account to explore the account features.
- Open `admin.html` to explore the demonstration admin dashboard.

The application stores its demo data in the browser. Clearing browser storage may remove saved accounts, cart contents, orders, messages, and custom products.

## Important Limitations

LUXE Hair is a **frontend portfolio project**, not a production-ready e-commerce system.

- **No backend or database:** application data is stored locally in the browser and does not synchronise between devices.
- **Demo authentication:** customer passwords are stored in plain text in localStorage. The admin password is also included in client-side JavaScript. Neither authentication flow provides real security.
- **No real payment processing:** the checkout interface simulates order placement. Do not enter real payment information.
- **No automatic email service:** reply actions open the user's default email application rather than sending messages from a server.
- **Browser-specific data:** accounts, orders, messages, and custom products are limited to the browser where they were created.

These limitations are intentional for this frontend demonstration. A real e-commerce application would require secure server-side authentication, database storage, payment-provider integration, and appropriate security controls.

## Learning Objectives

This project provided practical experience with:

- Structuring multi-page websites with HTML and CSS.
- Building responsive user interfaces.
- Manipulating the DOM with JavaScript.
- Working with arrays and modern JavaScript methods.
- Managing application data with localStorage and sessionStorage.
- Validating forms and handling user interactions.
- Organising JavaScript into reusable modules.
- Implementing shopping cart and checkout interface logic.

## Author

**Christian Sokari**

Frontend Developer | HTML, CSS & JavaScript

GitHub: [@CDS-hub01](https://github.com/CDS-hub01)

---

If you find this project useful, feel free to explore the repository and follow my progress as I continue developing my frontend skills.
