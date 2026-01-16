# Hostel Management System

A comprehensive web-based Hostel Management System designed to streamline hostel operations for educational institutions. This system facilitates student registration, hostel applications, room allocation, and communication between students, hostel managers, and administrators.

## 🎯 Features

### Student Features
- **User Registration & Authentication**: Secure signup and login system for students
- **Hostel Application**: Apply for different hostels (A, B, C, D, E, F)
- **Room Allocation**: View allocated rooms and room details
- **Profile Management**: Update personal information and view profile
- **Messaging**: Communicate with hostel managers
- **View Available Rooms**: Check empty/available rooms

### Admin Features
- **Dashboard**: Comprehensive admin dashboard for system management
- **Student Management**: View and manage all registered students
- **Hostel Manager Management**: Create and manage hostel manager accounts
- **Hostel Overview**: View all hostels and their details
- **Application Management**: Review and process hostel applications
- **Room Management**: Monitor room allocations and vacancies

### Hostel Manager Features
- **Manager Dashboard**: Dedicated dashboard for hostel managers
- **Room Allocation**: Allocate rooms to students
- **Room Management**: View allocated rooms, empty rooms, and handle room vacating
- **Student Communication**: Receive and respond to student messages
- **Profile Management**: Manage hostel manager profile

## 🛠️ Technology Stack

- **Backend**: PHP
- **Database**: MySQL
- **Frontend**: HTML5, CSS3, JavaScript
- **Framework**: Bootstrap 4
- **Icons**: Font Awesome
- **Server**: Apache (XAMPP/WAMP/LAMP)

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- PHP 7.0 or higher
- MySQL 5.7 or higher
- Apache Web Server
- XAMPP/WAMP/LAMP (recommended for easy setup)

## 🚀 Installation

### Step 1: Clone the Repository
```bash
git clone https://github.com/Savitha-2/Hostel-Management-System.git
cd Hostel-Management-System
```

### Step 2: Database Setup

1. Start your MySQL server (via XAMPP/WAMP/LAMP)

2. Create a new database:
   ```sql
   CREATE DATABASE hostel_management_system;
   ```

3. Import the database tables:
   - Navigate to the `database/` folder
   - Import the following SQL files in order:
     - `hostel_management_system_Student.sql`
     - `hostel_management_system_Hostel.sql`
     - `hostel_management_system_Room.sql`
     - `hostel_management_system_Hostel_Manager.sql`
     - `hostel_management_system_Application.sql`
     - `hostel_management_system_Message.sql`

   Or import all files using phpMyAdmin or MySQL command line.

### Step 3: Configure Database Connection

1. Open `includes/config.inc.php`
2. Update the database credentials:
   ```php
   $servername = "localhost"; // or your server name
   $dBUsername = "root";       // your MySQL username
   $dBPassword = "";           // your MySQL password (default is empty for XAMPP)
   $dBName = "hostel_management_system";
   ```

### Step 4: Deploy the Project

1. Copy the project folder to your web server directory:
   - **XAMPP**: `C:\xampp\htdocs\`
   - **WAMP**: `C:\wamp64\www\`
   - **LAMP**: `/var/www/html/`

2. Start Apache and MySQL services

3. Access the application:
   ```
   http://localhost/Hostel-Management-System/
   ```

## 📁 Project Structure

```
Hostel-Management-System/
│
├── admin/                    # Admin panel files
│   ├── admin_home.php
│   ├── admin_about.php
│   ├── admin_services.php
│   ├── admin_projects.php
│   ├── admin_contact.php
│   ├── admin_profile.php
│   ├── students.php
│   ├── create_hm.php         # Create hostel manager
│   └── manager_profile.php
│
├── includes/                 # Core PHP includes
│   ├── config.inc.php        # Database configuration
│   ├── login.inc.php         # Student login handler
│   ├── login-hm.inc.php      # Hostel manager login handler
│   ├── signup.inc.php        # Student signup handler
│   ├── hm_signup.php         # Hostel manager signup handler
│   ├── logout.inc.php        # Logout handler
│   └── hm_remove.php         # Remove hostel manager
│
├── database/                 # Database SQL files
│   ├── hostel_management_system_Student.sql
│   ├── hostel_management_system_Hostel.sql
│   ├── hostel_management_system_Room.sql
│   ├── hostel_management_system_Hostel_Manager.sql
│   ├── hostel_management_system_Application.sql
│   └── hostel_management_system_Message.sql
│
├── web_home/                 # Frontend assets
│   ├── css_home/             # Stylesheets
│   ├── js/                   # JavaScript files
│   ├── images/               # Image assets
│   └── webfonts/             # Font files
│
├── web/                      # Additional web assets
│   ├── css/
│   ├── images/
│   └── webfonts/
│
├── application_form.php      # Hostel application form
├── allocate_room.php         # Room allocation page
├── allocated_rooms.php       # View allocated rooms
├── empty_rooms.php           # View empty rooms
├── vacate_rooms.php          # Vacate room functionality
├── profile.php               # Student profile
├── home.php                  # Student home page
├── home_manager.php          # Hostel manager home
├── index.php                 # Landing page
├── login-hostel_manager.php  # Hostel manager login
├── signup.php                # Student signup
├── message_user.php          # Student messaging
├── message_hostel_manager.php # Manager messaging
└── README.md                 # This file
```

## 👥 User Roles

### 1. Student
- Register and login to the system
- Apply for hostel accommodation
- View allocated rooms
- Update profile information
- Send messages to hostel managers

### 2. Hostel Manager
- Login to manager dashboard
- Allocate rooms to students
- View and manage room allocations
- Handle room vacating requests
- Communicate with students

### 3. Administrator
- Full system access
- Manage students and hostel managers
- Create hostel manager accounts
- View all hostels and applications
- System-wide oversight

## 🗄️ Database Schema

The system uses the following main tables:

- **Student**: Stores student information (ID, name, contact, department, etc.)
- **Hostel**: Contains hostel details (ID, name, room capacity, etc.)
- **Room**: Room information (room number, hostel, occupancy status)
- **Hostel_Manager**: Manager account details
- **Application**: Student hostel applications
- **Message**: Communication between users

## 🔐 Security Notes

- Change default database credentials in production
- Implement password hashing (currently may need enhancement)
- Add input validation and sanitization
- Use prepared statements for all database queries
- Implement CSRF protection
- Add session timeout mechanisms

## 🎨 Customization

### Changing Hostel Names
Edit the hostel information in:
- `admin/admin_services.php`
- Database `Hostel` table

### Styling
Modify CSS files in:
- `web_home/css_home/style.css`
- `web/css/style.css`

### Database Configuration
Update connection settings in:
- `includes/config.inc.php`

## 🐛 Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Verify MySQL service is running
   - Check credentials in `config.inc.php`
   - Ensure database is created and tables are imported

2. **Page Not Found (404)**
   - Check Apache service is running
   - Verify file paths are correct
   - Check `.htaccess` if using URL rewriting

3. **Session Issues**
   - Ensure `session_start()` is called before any output
   - Check PHP session configuration

4. **Permission Errors**
   - Ensure web server has read/write permissions
   - Check file ownership on Linux systems

## 📝 License

This project appears to use templates from W3layouts. Please review the license files in the `templates/` directory for template usage rights.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Support

For issues, questions, or contributions, please open an issue on the GitHub repository.

## 🔄 Future Enhancements

Potential improvements for the system:
- Email notifications
- Payment integration for hostel fees
- Advanced reporting and analytics
- Mobile responsive improvements
- Enhanced security features
- Automated room allocation algorithms
- Document upload functionality
- Maintenance request system

---

**Note**: This is a web-based application. Ensure you have a proper web server environment (XAMPP/WAMP/LAMP) set up before running the application.
