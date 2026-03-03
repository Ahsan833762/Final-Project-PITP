# CodeCraft Studio

A full-featured web application with role-based authentication, admin dashboard, employee management, client management, order tracking, and payment processing system.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-green.svg)
![MySQL](https://img.shields.io/badge/MySQL-8.0%2B-orange.svg)

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Default Login Credentials](#default-login-credentials)
- [API Endpoints](#api-endpoints)
- [Database Schema](#database-schema)
- [Project Screenshots](#project-screenshots)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### User Management
- User registration and login
- Role-based authentication (Admin, User)
- Password hashing with bcrypt
- Session management
- Profile management

### Admin Dashboard
- Comprehensive analytics
- Real-time statistics
- Quick action buttons
- Recent activity feed

### Employee Management
- Add/Edit/Delete employees
- Employee profiles with photo
- Department and designation tracking
- Salary management
- Employment status tracking

### Client Management
- Company information
- Contact person details
- Client status tracking
- Complete contact history

### Order Management
- Create and track orders
- Order status updates
- Priority levels
- Assignment to employees

### Payment Tracking
- Payment recording
- Payment status (pending, completed, failed)
- Amount tracking
- Payment history

### Services & Messaging
- Service requests
- Customer service tickets
- Contact form submissions
- Message management

## 🛠 Tech Stack

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MySQL (mysql2)
- **Authentication:** express-session, bcryptjs
- **Validation:** express-validator
- **Security:** CORS, Helmet

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Custom styling
- **JavaScript** - Vanilla JS for interactivity
- **Fetch API** - AJAX requests

## 📁 Project Structure

```
codecraft-studio/
├── .env.example           # Environment variables template
├── .gitignore             # Git ignore rules
├── package.json           # Project dependencies
├── README.md              # Project documentation
├── server.js              # Main server file
├── start-server.bat       # Windows startup script
├── Database/
│   └── Codecraftstudio_Database.sql    # Database schema and sample data
└── public/
    ├── index.html         # Home page
    ├── login_temp.html   # Login page (temporary)
    ├── newlogin.html     # New login page
    ├── signup.html       # Registration page
    ├── dashboard.html    # User dashboard
    ├── admin.html        # Admin dashboard
    ├── admin-employees.html
    ├── admin-clients.html
    ├── admin-orders.html
    ├── admin-payments.html
    ├── admin-services.html
    ├── admin-messages.html
    ├── admin-settings.html
    ├── analytics.html
    ├── contact.html
    ├── about.html
    ├── services.html
    ├── portfolio.html
    ├── pricing.html
    ├── process.html
    ├── customer-services.html
    ├── profile.html
    ├── settings.html
    ├── messages.html
    ├── projects.html
    ├── project-details.html
    ├── payment.html
    ├── users.html
    └── style.css         # Main stylesheet
```

## ✅ Prerequisites

Before you begin, ensure you have met the following requirements:

1. **Node.js** (v18 or higher) - [Download](https://nodejs.org/)
2. **MySQL** (v8.0 or higher) - [Download](https://www.mysql.com/downloads/)
3. **Git** - [Download](https://git-scm.com/)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/codecraft-studio.git
cd codecraft-studio
```

### 2. Install Dependencies

```bash
npm install
```

This will install all required packages:
- express
- mysql2
- bcryptjs
- express-session
- body-parser
- cors
- dotenv
- express-validator

### 3. Configure Database

#### Option A: Using the SQL File (Recommended)

1. Open MySQL Workbench or phpMyAdmin
2. Import the database file:
   ```
   Database/Codecraftstudio_Database.sql
   ```

#### Option B: Automatic Database Creation

The server will automatically create the database and tables on first run. Just make sure MySQL is running.

### 4. Configure Environment Variables

Copy the `.env.example` file to `.env` and update the values:

```bash
cp .env.example .env
```

Edit `.env` with your configuration:

```env
# Server Configuration
PORT=3000
NODE_ENV=development

# Database Configuration
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=codecraft_studio

# Session Configuration
SESSION_SECRET=your-secret-key-change-this
```

**Important:** Replace `your_password` with your actual MySQL password.

## ▶️ Running the Application

### Development Mode

```bash
npm start
```

Or with Node.js directly:

```bash
node server.js
```

The server will start on `http://localhost:3000`

### Windows Quick Start

Double-click `start-server.bat` to start the server automatically.

## 🔐 Default Login Credentials

After setting up the database with sample data, you can use these credentials:

### Admin Account
- **Email:** admin@codecraft.com
- **Password:** admin123

### Demo User Account
- **Email:** user@codecraft.com
- **Password:** user123

**Note:** These accounts are created when you import the SQL file or when the server initializes the database for the first time.

## 📡 API Endpoints

### Authentication
- `POST /api/register` - Register new user
- `POST /api/login` - User login
- `POST /api/logout` - User logout
- `GET /api/user` - Get current user

### Users
- `GET /api/users` - Get all users
- `GET /api/users/:id` - Get user by ID
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

### Employees
- `GET /api/employees` - Get all employees
- `POST /api/employees` - Add employee
- `GET /api/employees/:id` - Get employee by ID
- `PUT /api/employees/:id` - Update employee
- `DELETE /api/employees/:id` - Delete employee

### Clients
- `GET /api/clients` - Get all clients
- `POST /api/clients` - Add client
- `GET /api/clients/:id` - Get client by ID
- `PUT /api/clients/:id` - Update client
- `DELETE /api/clients/:id` - Delete client

### Orders
- `GET /api/orders` - Get all orders
- `POST /api/orders` - Create order
- `GET /api/orders/:id` - Get order by ID
- `PUT /api/orders/:id` - Update order
- `DELETE /api/orders/:id` - Delete order

### Payments
- `GET /api/payments` - Get all payments
- `POST /api/payments` - Add payment
- `GET /api/payments/:id` - Get payment by ID
- `PUT /api/payments/:id` - Update payment
- `DELETE /api/payments/:id` - Delete payment

### Services
- `GET /api/services` - Get all services
- `POST /api/services` - Create service request
- `GET /api/services/:id` - Get service by ID
- `PUT /api/services/:id` - Update service status
- `DELETE /api/services/:id` - Delete service

### Messages
- `GET /api/messages` - Get all messages
- `POST /api/messages` - Send message
- `PUT /api/messages/:id/read` - Mark as read
- `DELETE /api/messages/:id` - Delete message

### Analytics
- `GET /api/analytics` - Get analytics data
- `POST /api/analytics` - Track event

## 🗄 Database Schema

### Users Table
```sql
users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(20),
    password VARCHAR(255),
    role ENUM('admin', 'user'),
    status ENUM('active', 'inactive'),
    created_at TIMESTAMP
)
```

### Employees Table
```sql
employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    phone VARCHAR(20),
    cnic VARCHAR(20),
    designation VARCHAR(100),
    department VARCHAR(100),
    salary DECIMAL(10, 2),
    joining_date DATE,
    address TEXT,
    photo VARCHAR(255),
    status ENUM('active', 'inactive', 'terminated'),
    created_at TIMESTAMP
)
```

### Additional Tables
- `clients` - Client information
- `orders` - Order management
- `payments` - Payment tracking
- `services` - Service requests
- `contact_messages` - Contact form submissions
- `analytics` - User activity tracking

## 🔧 Troubleshooting

### Common Issues

#### 1. Database Connection Error
```
Error: Database connection error
```
**Solution:** 
- Make sure MySQL is running
- Check your `.env` file for correct credentials
- Ensure the database exists

#### 2. Port Already in Use
```
Error: listen EADDRINUSE: address already in use :::3000
```
**Solution:**
- Kill the process using port 3000:
  ```bash
  # Windows
  netstat -ano | findstr :3000
  taskkill /PID <PID> /F
  ```
- Or change the port in `.env`

#### 3. Module Not Found
```
Error: Cannot find module 'express'
```
**Solution:**
```bash
npm install
```

#### 4. SQL Syntax Error
**Solution:**
- Make sure you're using MySQL 8.0+
- Check that the database was created properly

### Getting Help

If you encounter any other issues, please:
1. Check the console error messages
2. Verify your Node.js and MySQL versions
3. Ensure all dependencies are installed correctly

## 📝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**M. Ahsan Shah**
- PITP Phase-2 Batch III Student

---

<p align="center">Made with ❤️ by CodeCraft Studio</p>
