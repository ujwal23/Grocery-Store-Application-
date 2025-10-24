# 🛒 Grocery Store Web Application

A three-tier full-stack grocery store management web application built using Python (Flask), MySQL and HTML/CSS/JavaScript.  
This project demonstrates how a complete software system is built — from UI to backend to database. :contentReference[oaicite:1]{index=1}

---

## 🚀 Features

- Clean and responsive front-end built in HTML, CSS and JavaScript  
- Backend server implemented in Python using the Flask framework :contentReference[oaicite:2]{index=2}  
- MySQL database for persistent storage of products, orders, customers  
- User workflows including browsing products, placing orders, viewing order history  
- Modular, three-tier architecture separating UI, business logic and data access  

---

## 🧩 Project Structure

python_projects_grocery_webapp/
│
├── backend/ # Python & Flask server modules
│ ├── dao/ # Data-access objects (MySQL interactions)
│ ├── models/ # Business models (product, order, customer)
│ └── main.py # Entry point for the Flask app
├── frontend/ # UI files (HTML, CSS, JS)
│ └── templates/ # HTML templates used by Flask
└── database/ # SQL scripts for schema / seed data


---

## 🧠 How It Works

1. A user accesses the web UI and browses available grocery items.  
2. Front-end sends requests via Flask endpoints (HTTP) to the backend.  
3. The backend retrieves or updates data in the MySQL database (orders, products, users).  
4. When an order is placed, the backend records the order in `orders` and `order_details` tables.  
5. The UI refreshes to reflect updated inventory, user order history, etc.  

---

## ⚙️ Technology Stack

- **Backend**: Python + Flask  
- **Frontend**: HTML, CSS, JavaScript  
- **Database**: MySQL  
- **Architecture**: Three-tier (UI → Business Logic → Data Access)  
- Follows MVC-style separation of concerns and modular code in `dao` and `models` :contentReference[oaicite:3]{index=3}

---

## 📊 Key Functionality Modules

| Module              | Description |
|---------------------|-------------|
| Product Catalog     | Create, read, update, delete grocery items; show listings to users |
| Shopping Cart & Order | Add items, compute totals, persist order with details |
| Order History       | Display past orders for a user; link to order details |
| Authentication & Users | (If implemented) Manage user login, profile and security |
| Data Access Layer   | `dao` modules handling MySQL queries for separation of concerns |

---

