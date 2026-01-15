# PHP CRUD Operation (Create, Read, Update, Delete)

A simple **PHP CRUD application** demonstrating how to perform basic database operations using **PHP** and **MySQL**. This project is beginner-friendly and suitable for learning or small internal tools.

---

## ✨ Features

* Create new records
* Read/display records in a table
* Update existing records
* Delete records
* Clean and simple UI
* MySQL database integration

---

## 🛠️ Technologies Used

* PHP (Core PHP)
* MySQL
* HTML5
* CSS3
* Bootstrap (optional)

---

## 📁 Project Structure

```
php-crud/
│── config/
│   └── db.php
│── create.php
│── index.php
│── edit.php
│── delete.php
│── assets/
│   └── style.css
│── README.md
```

---

## ⚙️ Database Setup

Create a database and table using the following SQL:

```sql
CREATE DATABASE php_crud;

USE php_crud;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🔌 Database Configuration

Edit `config/db.php`:

```php
<?php
$conn = mysqli_connect("localhost", "root", "", "php_crud");

if (!$conn) {
    die("Database connection failed: " . mysqli_connect_error());
}
?>
```

---

## 🚀 How to Run

1. Install **XAMPP/WAMP/LAMP**
2. Clone or download this repository
3. Place the project inside `htdocs`
4. Import the database SQL
5. Open browser and visit:

   ```
   http://localhost/php-crud/
   ```

---

## 📌 CRUD Pages Overview

| File         | Description      |
| ------------ | ---------------- |
| `index.php`  | List all records |
| `create.php` | Add new record   |
| `edit.php`   | Update record    |
| `delete.php` | Delete record    |

---

## 🔒 Security Notes

* Use prepared statements (PDO/MySQLi) to prevent SQL injection
* Validate and sanitize user input
* Add CSRF protection for production use

---

## 📷 Screenshot (Optional)

*Add screenshots here if needed*

---

## 📄 License

This project is open-source and free to use for learning purposes.

---

## 👨‍💻 Author

**Shahbaj**
PHP Developer | Software Engineer

---

If you want this README customized for **PDO**, **AJAX CRUD**, or **Laravel-style structure**, feel free to ask 👍
