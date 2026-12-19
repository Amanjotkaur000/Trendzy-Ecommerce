
# Trendzy – Django E-Commerce Website

A full-stack e-commerce web application developed using Python and Django. Trendzy provides a simple and user-friendly shopping experience with product browsing, category filtering, shopping cart management, and order placement.

## Project Overview

Trendzy is an online shopping platform where users can explore products, view product details, add items to their cart, and place orders. The application also includes an admin panel for managing products and categories.

## Features

- User Registration and Login
- Product Listing and Category Filtering
- Product Details Page
- Add to Cart and Remove from Cart
- Shopping Cart Management
- Checkout and Order Placement
- Order History
- Django Admin Panel for Product Management
- Responsive User Interface

## Screenshots

## Screenshots

### Homepage
![Trendzy Homepage](screenshots/homepage.png)

### Product Details
![Product Details](screenshots/product-detail.png)

### Shopping Cart
![Shopping Cart](screenshots/cart.png)

### Checkout
![Checkout](screenshots/checkout.png)

<!-- Uncomment these lines after adding the matching screenshot files -->

<!--
### Homepage
![Trendzy Homepage](screenshots/homepage.png)

### Product Details
![Product Details](screenshots/product-detail.png)

### Shopping Cart
![Shopping Cart](screenshots/cart.png)

### Checkout
![Checkout](screenshots/checkout.png)
-->

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend Programming |
| Django | Web Framework |
| HTML5 | Page Structure |
| CSS3 | Styling |
| Bootstrap 5 | Responsive UI |
| SQLite | Database |
| Git & GitHub | Version Control |

## Project Structure

```text
Trendzy-Ecommerce/
│
├── ecommerce/
├── store/
├── templates/
│   └── store/
├── static/
├── screenshots/
├── manage.py
├── requirements.txt
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Amanjotkaur000/Trendzy-Ecommerce.git
```

### 2. Navigate to Project Directory

```bash
cd Trendzy-Ecommerce
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Apply Database Migrations

```bash
python manage.py migrate
```

### 7. Run Development Server

```bash
python manage.py runserver
```

Open your browser and visit:

http://127.0.0.1:8000/

## Learning Outcomes

- Understanding Django MVT architecture
- Working with Django models, views, and templates
- Implementing authentication functionality
- Managing database operations using Django ORM
- Building frontend pages using HTML, CSS, and Bootstrap
- Implementing shopping cart and order management functionality

## Author

**Amanjot Kaur**

GitHub: [Amanjotkaur000](https://github.com/Amanjotkaur000)

## Original Project Attribution

This project was developed by extending and customizing an existing Trendzy Django e-commerce project. Original source and contributions are acknowledged through the repository's Git history.

---

*Built with Python and Django.*
