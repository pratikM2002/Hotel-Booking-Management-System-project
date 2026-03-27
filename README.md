# 🏨 7 Seas Hotel - Hotel Booking Management System

A comprehensive hotel booking and management system built with PHP and MySQL. This web application provides a complete solution for hotel room reservations, user management, and administrative controls.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![PHP](https://img.shields.io/badge/PHP-8.2-purple.svg)
![MySQL](https://img.shields.io/badge/MySQL-8.0-orange.svg)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.0-purple.svg)

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Database Setup](#database-setup)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Admin Panel](#admin-panel)
- [Security Features](#security-features)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## ✨ Features

### User Features
- 🔐 User registration and authentication system
- 🏠 Browse available rooms with detailed information
- 📅 Real-time room availability checking
- 💳 Online booking and reservation management
- 🧾 Invoice generation for bookings
- 👤 User profile management
- 📱 Responsive design for all devices

### Admin Features
- 📊 Comprehensive admin dashboard
- 🛏️ Room management (Add, Edit, Delete rooms)
- 👥 User management and monitoring
- 📖 Booking management and tracking
- 🏢 Facilities and amenities management
- 📈 Booking statistics and reports

### Additional Features
- 🎨 Modern and intuitive user interface
- 🔍 Advanced search and filtering
- 📸 Image slider for hotel showcase
- 🏖️ Facilities showcase page
- 📞 Contact page
- ℹ️ About page with hotel information

## 🛠️ Tech Stack

**Frontend:**
- HTML5, CSS3, JavaScript
- Bootstrap 5.x
- Swiper.js (Image Slider)
- Font Awesome (Icons)
- AJAX (Asynchronous operations)

**Backend:**
- PHP 8.2
- MySQL/MariaDB 10.4

**Server:**
- Apache Web Server
- phpMyAdmin (Database Management)

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **PHP** >= 8.0
- **MySQL/MariaDB** >= 8.0 / 10.4
- **Apache Server** (XAMPP, WAMP, or LAMP recommended)
- **Web Browser** (Chrome, Firefox, Safari, or Edge)
- **Git** (for cloning the repository)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/pratikM2002/7-seas-hotel.git
cd 7-seas-hotel
```

### 2. Move Project to Web Server Directory

**For XAMPP:**
```bash
# Windows
move 7_Seas_Hotel C:\xampp\htdocs\

# Linux/Mac
mv 7_Seas_Hotel /opt/lampp/htdocs/
```

**For WAMP:**
```bash
move 7_Seas_Hotel C:\wamp64\www\
```

### 3. Start Your Web Server

**XAMPP:**
- Open XAMPP Control Panel
- Start Apache and MySQL services

**WAMP:**
- Start WAMP Server from system tray

## 🗄️ Database Setup

### 1. Create Database

Open phpMyAdmin (usually at `http://localhost/phpmyadmin`)

```sql
CREATE DATABASE 7_seas_db;
```

### 2. Import Database Schema

1. Navigate to the `database` folder in your project
2. Locate the file `7_seas_db.sql`
3. In phpMyAdmin:
   - Select the `7_seas_db` database
   - Click on the "Import" tab
   - Choose the `7_seas_db.sql` file
   - Click "Go" to import

### 3. Verify Tables

After import, you should see the following tables:
- `admin_cred` - Admin credentials
- `book_rooms` - Room bookings
- `rooms` - Room information
- `users` - User accounts
- `facilities` - Hotel facilities

## ⚙️ Configuration

### Database Configuration

Edit the database connection settings in:

**File:** `admin/include/db_config.php`

```php
<?php
$hname = 'localhost';      // Database host
$uname = 'root';           // Database username
$pass = '';                // Database password
$db = '7_seas_db';         // Database name

$con = mysqli_connect($hname, $uname, $pass, $db);
?>
```

### Default Admin Credentials

```
Username: admin
Password: admin123
```

**⚠️ IMPORTANT:** Change the default admin password immediately after first login for security purposes.

## 💻 Usage

### Accessing the Application

1. **User Frontend:**
   ```
   http://localhost/7_Seas_Hotel/
   ```

2. **Admin Panel:**
   ```
   http://localhost/7_Seas_Hotel/admin/
   ```

### User Workflow

1. **Register/Login:** Create an account or login with existing credentials
2. **Browse Rooms:** Explore available rooms with facilities
3. **Check Availability:** Select dates to check room availability
4. **Book Room:** Complete booking with required details
5. **View Invoice:** Generate and download booking invoice
6. **Manage Bookings:** View and manage your reservations

### Admin Workflow

1. **Login:** Access admin panel with admin credentials
2. **Dashboard:** View booking statistics and overview
3. **Manage Rooms:** Add, edit, or remove rooms
4. **Manage Users:** Monitor and manage user accounts
5. **Handle Bookings:** Process and manage all bookings
6. **Update Facilities:** Maintain hotel facilities information

## 📁 Project Structure

```
7_Seas_Hotel/
├── admin/                      # Admin panel
│   ├── ajax/                   # AJAX handlers
│   │   ├── rooms.php
│   │   └── users.php
│   ├── css/                    # Admin stylesheets
│   │   └── common.css
│   ├── include/                # Admin includes
│   │   ├── db_config.php       # Database configuration
│   │   ├── essentials.php      # Helper functions
│   │   ├── header_admin.php    # Admin header
│   │   ├── links.php           # CSS/JS links
│   │   └── scripts.php         # JavaScript includes
│   ├── scripts/                # Admin JavaScript
│   │   ├── rooms.js
│   │   └── users.js
│   ├── bookings.php            # Booking management
│   ├── index_admin.php         # Admin dashboard
│   ├── logout.php              # Admin logout
│   ├── rooms.php               # Room management
│   └── users.php               # User management
├── ajax/                       # Frontend AJAX handlers
│   ├── confirm_booking_old.php
│   └── login_register.php
├── css/                        # Frontend stylesheets
│   └── common.css
├── database/                   # Database files
│   └── 7_seas_db.sql          # Database schema and data
├── images/                     # Image assets
│   ├── about/                  # About page images
│   ├── facilities/             # Facility icons
│   ├── rooms/                  # Room images
│   ├── slider/                 # Homepage slider images
│   └── users/                  # User profile images
├── include/                    # Frontend includes
│   ├── footer.php              # Footer component
│   ├── header.php              # Header component
│   └── links.php               # CSS/JS links
├── about.php                   # About page
├── confirm_booking.php         # Booking confirmation
├── contact.php                 # Contact page
├── facilities.php              # Facilities page
├── index.php                   # Homepage
├── invoice.php                 # Invoice generation
├── logout.php                  # User logout
├── rooms.php                   # Rooms listing
└── room_details.php            # Room details page
```

## 🔐 Admin Panel

### Dashboard Features

- Real-time booking statistics
- Recent bookings overview
- Quick access to management modules
- User activity monitoring

### Room Management

- Add new rooms with details
- Upload room images
- Set pricing and availability
- Assign facilities to rooms
- Enable/disable rooms

### User Management

- View all registered users
- User account status management
- User booking history
- User profile information

### Booking Management

- View all bookings
- Booking status tracking
- Booking details and invoices
- Booking confirmation/cancellation

## 🔒 Security Features

- **SQL Injection Prevention:** Prepared statements with mysqli
- **XSS Protection:** Input sanitization and filtering
- **Password Security:** Encrypted password storage
- **Session Management:** Secure session handling
- **Input Validation:** Server-side and client-side validation
- **CSRF Protection:** Token-based form submission

### Input Filtration Function

```php
function filteration($data) {
    foreach($data as $key => $value) {
        $value = trim($value);
        $value = stripslashes($value);
        $value = strip_tags($value);
        $value = htmlspecialchars($value);
        $data[$key] = $value;
    }
    return $data;
}
```

### Coding Standards

- Follow PSR-12 coding standards for PHP
- Use meaningful variable and function names
- Comment complex logic
- Write clean, readable code
- Test thoroughly before submitting


## 🐛 Known Issues

- None currently reported

## 🔮 Future Enhancements

- [ ] Payment gateway integration
- [ ] Email notification system
- [ ] Multi-language support
- [ ] Advanced reporting and analytics
- [ ] Mobile application
- [ ] Room rating and review system
- [ ] Calendar view for bookings
- [ ] Discount and promo code system
- [ ] SMS notifications
- [ ] Social media integration



**Project Maintainer:** PRATIK MAHIDA

- Email: your.pratikmahida2002@gmail.com
- LinkedIn: [PRATIK MAHIDA](https://linkedin.com/in/pratikmahida)
- GitHub: [@pratikM2002](https://github.com/pratikM2002)

**Project Link:** [https://github.com/pratikM2002/7-seas-hotel](https://github.com/pratikM2002/7-seas-hotel)

## 🙏 Acknowledgments

- Bootstrap team for the excellent CSS framework
- Swiper.js for the image slider component
- Font Awesome for the icon library
- PHP and MySQL communities for extensive documentation
- All contributors who help improve this project

## 💡 Support

If you found this project helpful, please give it a ⭐️

For support, email pratikmahida2002@gmail.com or create an issue in the repository.

---

** Made with ❤️ by PRATIK MAHIDA **
