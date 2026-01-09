
# 🎂 SweetBite Cakes – E-Commerce Website

A full-stack **Flask-based e-commerce web application** for online cake ordering with user authentication, cart, wishlist, custom cake requests, and an admin management dashboard.

---

## 🚀 Features

### 👤 User Features
- User Registration & Login (Flask-Login)
- Browse cakes with flavour filter
- Add cakes to Cart and Wishlist
- Checkout with address details
- Simulated payment flow
- Custom cake request with image upload

### 🛠️ Admin Features
- Admin login access
- Add & delete cakes with images
- View and manage customer orders
- Confirm or cancel orders
- View custom cake requests with uploaded images
- View registered users

---

## 🧰 Tech Stack
- **Backend:** Python, Flask
- **Database:** SQLite, SQLAlchemy ORM
- **Frontend:** HTML, CSS, JavaScript, Jinja2
- **Authentication:** Flask-Login, Werkzeug
- **File Uploads:** Secure image handling
- **Version Control:** Git, GitHub

---

## 🗂️ Project Structure

```

cake_ecommerce/
│
├── app.py
├── models.py
├── config.py
├── requirements.txt
│
├── instance/
│   └── cake_new.db
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── cart.html
│   ├── wishlist.html
│   ├── checkout.html
│   ├── payment.html
│   ├── custom_order.html
│   ├── admin_dashboard.html
│   └── admin_add_cake.html
│
├── static/
│   ├── css/
│   │   └── style.css
│   ├── uploads/
│   └── images/
│
└── README.md

````

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/sweetbite-cakes.git
cd sweetbite-cakes
````

### 2️⃣ Create virtual environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Run the application

```bash
python app.py
```

### 🌐 Visit

```
http://127.0.0.1:5000/
```

---

## 🔐 Admin Access

Create a user with username:

```
admin
```

**Admin-only routes:**

* `/admin_dashboard`
* `/admin_add_cake`

---

## 🧠 Key Learnings

* Flask application structure
* SQLAlchemy ORM relationships
* User authentication & session handling
* Secure image upload handling
* Jinja2 templating & dynamic UI rendering
* Real-world CRUD operations
* Role-based access (Admin vs User)

---

## 🔮 Future Enhancements

* Payment gateway integration (Razorpay / Stripe)
* Email notifications
* Product ratings & reviews
* Order tracking
* Deployment on AWS / Render / Railway
* REST API for mobile apps

---

## 👨‍💻 Author

**Dipalee Patil**
Aspiring Full-Stack / Data Engineer
Built as a learning-oriented real-world Flask project

````
