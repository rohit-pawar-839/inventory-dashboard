# inventory-dashboard
# Inventory Dashboard

A modern and responsive **Inventory Management Dashboard** built to manage products, stock, sales, purchases, suppliers, and analytics efficiently.

---

## 🚀 Features

- Product Management
- Category Management
- Inventory Tracking
- Sales Management
- Purchase Management
- Supplier Management
- Dashboard Analytics
- Low Stock Alerts
- Search & Filter
- Responsive Design
- User Authentication

---

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- Bootstrap
- PHP
- MySQL
- AJAX
- Chart.js

---

## 📂 Project Structure

```bash
inventory-dashboard/
│
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
├── auth/
│   ├── login.php
│   ├── register.php
│   └── db.php
│
├── dashboard/
│   ├── index.php
│   ├── products.php
│   ├── sales.php
│   ├── purchases.php
│   └── reports.php
│
├── database/
│   └── inventory.sql
│
├── includes/
│   ├── header.php
│   └── footer.php
│
└── README.md
```

---

## ⚙️ Installation

### 1. Clone Repository

```bash
git clone https://github.com/your-username/inventory-dashboard.git
```

---

### 2. Move Project Folder

For XAMPP:

```bash
htdocs/
```

For WAMP:

```bash
www/
```

---

### 3. Create Database

Open phpMyAdmin and create database:

```sql
inventory_dashboard
```

Import:

```bash
database/inventory.sql
```

---

### 4. Configure Database

Open:

```bash
auth/db.php
```

Update database credentials:

```php
<?php
$conn = mysqli_connect("localhost","root","","inventory_dashboard");
?>
```

---

### 5. Run Project

```bash
http://localhost/inventory-dashboard
```

---

## 📊 Modules

| Module | Description |
|---|---|
| Products | Manage products |
| Inventory | Track stock |
| Sales | Sales records |
| Purchases | Purchase records |
| Suppliers | Supplier management |
| Reports | Analytics & reports |

---

## 📸 Screenshots

```md
![Dashboard](assets/images/dashboard.png)
```

---

## 🔐 Default Login

```bash
Email: admin@example.com
Password: admin123
```

---

## 📈 Future Improvements

- Barcode Scanner
- Invoice PDF Export
- Dark Mode
- API Integration
- Email Notifications

---

## 🤝 Contribution

1. Fork Repository
2. Create Branch

```bash
git checkout -b feature-name
```

3. Commit Changes

```bash
git commit -m "Added new feature"
```

4. Push Code

```bash
git push origin feature-name
```

5. Create Pull Request

---

## 📝 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Rohit Pawar**

- GitHub: your-github-profile
- LinkedIn: your-linkedin-profile

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub.
