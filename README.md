# 🌍 Tourism Management System (PHP & MySQL)

A full-featured web application for browsing, booking and managing tour packages. It has a public-facing site for travellers and a separate admin panel for managing packages, bookings, users, enquiries and support tickets.

![PHP](https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-5.7%2B-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-3-7952B3?logo=bootstrap&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Default Credentials](#-default-credentials)
- [Database Schema](#-database-schema)
- [Screenshots](#-screenshots)
- [Security Notes](#-security-notes)
- [Roadmap](#-roadmap)

---

## ✨ Features

### 👤 User Module
- Registration, login and logout
- Browse all tour packages and view full package details
- Book a package with date selection
- View tour booking history and booking status
- Raise support tickets / issues and track replies
- Submit enquiries through a contact form
- Update profile and change or recover password

### 🛠️ Admin Module
- Secure admin login with dashboard overview
- Create, update and manage tour packages (with image upload)
- Manage bookings (confirm / cancel)
- Manage registered users and view their bookings
- View and respond to enquiries
- Handle user-raised issues / tickets
- Edit static pages (About Us, Terms, Privacy, Contact) through a built-in rich-text editor
- Change admin password and profile

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | PHP (PDO for database access) |
| Database | MySQL / MariaDB |
| Frontend | HTML5, CSS3, JavaScript, jQuery, Bootstrap 3 |
| Server | Apache (XAMPP / WAMP / LAMP / MAMP) |

---

## 📂 Project Structure

```
Tourism-Management-System/
├── database/
│   └── tms.sql              # Database schema + sample data
├── tms/
│   ├── admin/               # Admin panel
│   ├── css/  js/  fonts/    # Front-end assets
│   ├── images/              # Site images
│   ├── includes/            # config.php, header, footer, sign-in/up modals
│   ├── index.php            # Home page
│   ├── package-list.php     # All packages
│   ├── package-details.php  # Package details + booking
│   ├── tour-history.php     # User bookings
│   ├── profile.php          # User profile
│   └── ...
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 Installation

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) (or WAMP / LAMP / MAMP) with **PHP 7.4+** and **MySQL 5.7+**
- A web browser
- Git (optional, for cloning)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/Tourism-Management-System.git
   ```

2. **Copy the app into your web root**

   Copy the `tms` folder into your server's web root, e.g. `C:\xampp\htdocs\` (Windows) or `/opt/lampp/htdocs/` (Linux).

3. **Start Apache and MySQL** from the XAMPP Control Panel.

4. **Create the database**
   - Open **phpMyAdmin** at `http://localhost/phpmyadmin`
   - Create a new database named **`tms`**
   - Select it, go to **Import**, and choose `database/tms.sql`

5. **Check database credentials** (change only if yours differ from the XAMPP defaults)

   Edit both files:
   - `tms/includes/config.php`
   - `tms/admin/includes/config.php`

   ```php
   define('DB_HOST', 'localhost');
   define('DB_USER', 'root');
   define('DB_PASS', '');
   define('DB_NAME', 'tms');
   ```

6. **Run the application**
   - User site: <http://localhost/tms>
   - Admin panel: <http://localhost/tms/admin>

---

## 🔑 Default Credentials

| Role | Username / Email | Password |
|------|------------------|----------|
| Admin | `admin` | `Test@123` |
| User | `test@gmail.com` | `Test@123` |

> ⚠️ These are demo credentials for local testing only. Change them immediately if you deploy anywhere public.

---

## 🗄️ Database Schema

Database name: `tms`

| Table | Purpose |
|-------|---------|
| `admin` | Administrator accounts |
| `tblusers` | Registered users |
| `tbltourpackages` | Tour packages (name, type, location, price, features, image) |
| `tblbooking` | Package bookings and their status |
| `tblenquiry` | Enquiries submitted from the contact form |
| `tblissues` | User support tickets and admin remarks |
| `tblpages` | Editable static page content |

---

## 📸 Screenshots

> Add screenshots to a `screenshots/` folder and link them here.

| Home Page | Package Details |
|-----------|-----------------|
| ![Home](screenshots/home.png) | ![Details](screenshots/package-details.png) |

| Admin Dashboard | Manage Bookings |
|-----------------|-----------------|
| ![Dashboard](screenshots/admin-dashboard.png) | ![Bookings](screenshots/manage-bookings.png) |

---

## 🔒 Security Notes

This project is intended for **learning and demonstration**. Before any production use, consider:

- Passwords are hashed with **MD5**, which is insecure. Migrate to `password_hash()` / `password_verify()`.
- Add **CSRF protection** to forms and validate/sanitize file uploads.
- Move database credentials to environment variables or a config file excluded from Git.
- Use a dedicated MySQL user (not `root`) with a strong password.
- Serve over **HTTPS** and disable PHP error display in production.

---

## 🗺️ Roadmap

- [ ] Replace MD5 with bcrypt/Argon2 password hashing
- [ ] Online payment gateway integration
- [ ] Email notifications for bookings and enquiries
- [ ] Search and filter packages by price, location and type
- [ ] Reviews and ratings for packages
- [ ] Responsive/mobile UI refresh

---
