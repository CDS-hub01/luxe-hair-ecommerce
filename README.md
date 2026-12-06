# LUXE Hair | E-Commerce Website

A responsive, multi-page hair e-commerce frontend built with **HTML5, CSS3, and vanilla JavaScript**. LUXE Hair demonstrates how core frontend technologies can be used to create an interactive shopping experience, from product discovery and cart management to a simulated checkout and order-history flow.

This project was built to practise JavaScript, DOM manipulation, browser storage, form validation, and modular frontend development.

## Project Overview

LUXE Hair is a hair-product storefront concept with a product catalogue, product detail pages, shopping cart, customer account interfaces, order history, and a browser-based admin dashboard.

The application runs entirely in the browser. It does not currently use a backend, database, or real payment gateway.

## Features

### Storefront
- Responsive multi-page website.
- Product catalogue with search, category filtering, price filtering, and sorting.
- Individual product detail pages.
- Product stock indicators and related-product recommendations.
- Dark mode with a saved theme preference.
- Mobile navigation with an interactive hamburger menu.

### Shopping Cart
- Add products to the cart.
- Increase or decrease product quantities.
- Remove products from the cart.
- Calculate item subtotals and cart totals.
- Preserve cart data using browser localStorage.

### Checkout Experience
- Shipping information form with input validation.
- Payment method selection interface.
- Conditional payment-method fields.
- Order summary and review step.
- Simulated order confirmation with a generated order reference.

**Important:** Checkout is a frontend demonstration. No actual payment is processed. Do not enter real card or bank details.

### Customer Account Interface
- Customer registration and login interfaces.
- Basic client-side form validation.
- Login-required checkout flow.
- Customer order-history page.

### Admin Dashboard
- Client-side admin password gate.
- Overview of locally stored orders, messages, revenue, and products.
- View and manage demonstration orders.
- Mark orders and messages as handled.
- Delete stored orders, messages, and custom products.
- Add products with image upload and preview.
- Prepare customer replies using the device's default email application.

The admin dashboard is a demonstration interface, not a protected administration system.

## Technologies Used

- **HTML5** for page structure and semantic markup.
- **CSS3** for responsive layouts, styling, Flexbox, CSS Grid, and custom properties.
- **JavaScript (ES6+)** for DOM manipulation, event handling, array methods, and ES modules.
- **localStorage** for browser-based demo data such as users, cart contents, orders, messages, and custom products.
- **sessionStorage** for temporary browser-session state.
- **FileReader API** for reading selected product images for previews and local demonstration storage.
- **Font Awesome** for interface icons.

## Project Structure

```text
luxe-hair-ecommerce/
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
├── README.md
│
├── css/
│   ├── about.css
│   ├── admin.css
│   ├── cart.css
│   ├── checkout.css
│   ├── home.css
│   ├── login.css
│   ├── my-orders.css
│   ├── product.css
│   ├── register.css
│   └── shop.css
│
└── js/
    ├── about.js
    ├── admin.js
    ├── cart.js
    ├── checkout.js
    ├── login.js
    ├── my orders.js
    ├── product-store.js
    ├── product.js
    ├── products.js
    ├── register.js
    └── script.js
```

## Getting Started

You can run this project locally without installing a frontend framework or build tool.

1. Clone the repository:

   ```bash
   git clone https://github.com/CDS-hub01/luxe-hair-ecommerce.git
   ```

2. Open the project folder in your code editor.
3. Start a local development server, such as the **Live Server** extension in Visual Studio Code.
4. Open `index.html` through the local server.

A local server is recommended because the project uses JavaScript ES modules.

## Demo Usage

- Visit the home page and browse the product catalogue.
- Use the search, filtering, and sorting controls.
- Open a product page and add an item to your cart.
- Update quantities or remove items from the cart.
- Continue to checkout and explore the order-review flow.
- Create a demonstration customer account to explore account features.
- Open `admin.html` to explore the demonstration admin dashboard.

The application stores demonstration data in the current browser. Clearing browser storage may remove saved accounts, cart contents, orders, messages, and custom products.

## Important Limitations and Security Notes

LUXE Hair is a **frontend portfolio project**, not a production-ready e-commerce system.

- **No backend or database:** Application data is stored locally in the browser and does not synchronize between devices.
- **Insecure demonstration authentication:** Customer passwords are stored in plain text in localStorage. The admin password is included in client-side JavaScript. Both can be inspected by visitors and must never be treated as real authentication.
- **No protected admin access:** Hiding the admin interface behind a client-side password check does not prevent users from inspecting or modifying browser code and storage.
- **No real payment processing:** The checkout interface simulates order placement. No payment provider is connected. Never enter real payment credentials.
- **No server-side order fulfilment:** Orders are stored locally and are not sent to a merchant or fulfilment service.
- **No automatic email service:** Reply actions open the user's default email application rather than sending messages from a server.
- **Browser-specific data:** Accounts, orders, messages, and custom products are limited to the browser where they were created.
- **Local image storage:** Uploaded product images are handled in the browser for this demonstration and are not uploaded to a server.

Do not use this project to collect real customer credentials, payment information, or sensitive personal data. A production implementation would need secure server-side authentication, database storage, authorization checks, trusted payment-provider integration, and server-side validation.

## Learning Objectives

This project provides practical experience with:

- Structuring multi-page websites with HTML and CSS.
- Building responsive user interfaces.
- Manipulating the DOM with JavaScript.
- Working with arrays and modern JavaScript methods.
- Managing application data with localStorage and sessionStorage.
- Validating forms and handling user interactions.
- Organizing JavaScript into reusable ES modules.
- Implementing shopping-cart and checkout-interface logic.
- Reading local files with the browser FileReader API.

## Author

**Christian Sokari**

Frontend Developer | HTML, CSS & JavaScript

GitHub: [@CDS-hub01](https://github.com/CDS-hub01)

---

Built as part of my frontend development portfolio.
