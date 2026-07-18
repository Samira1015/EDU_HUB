# EduHub

EduHub is a PHP-based student platform where students can connect, share resources, and help each other. It includes a full admin panel to manage everything.

## Features

-  **Tuition & Instructors** – Post tuition requests, register as a tutor, browse instructors
-  **Book Marketplace** – Upload, buy, and sell used books
-  **Item Marketplace** – Buy and sell student items
-  **Blood Donation** – Request and find blood donors
-  **Chat** – Message other students
-  **Posts** – Share updates and posts with the community
-  **Ranking** – Student ranking system
-  **Skills Development** – Skill-building resources
-  **OTP Verification** – Secure signup with email OTP (via PHPMailer)
-  **Admin Panel** – Approve/reject blood requests, books, items, posts, and instructors

## Tech Stack
- **Backend:** PHP (MySQLi)
- **Database:** MySQL
- **Email:** PHPMailer
- **Frontend:** HTML, CSS, JavaScript

## Getting Started (XAMPP)

1. Install [XAMPP](https://www.apachefriends.org/) and start **Apache** + **MySQL**.
2. Copy this project folder into `htdocs/` (e.g. `C:\xampp\htdocs\eduhub`).
3. Open `http://localhost/phpmyadmin`, create a new database named **`Edu_Hub`**.
4. Import `eduhub.sql` into that database (Import tab → choose file → Go).
5. Check `db_connect.php` — default XAMPP settings already work:
   ```php
   $servername = "localhost";
   $username = "root";
   $password = "";
   $dbname = "EduHub";
   ```
6. Open `http://localhost/eduhub/` in your browser 🎉

## Folder Structure

```
EduHub-main/
├── uploads/          # user-uploaded files (images, pdf, etc.)
├── vendor/           # PHPMailer library
├── eduhub.sql        # database schema
├── db_connect.php    # database connection
├── index.php         # entry point
└── ...               # feature pages (blood.php, chat.php, posts.php, etc.)
```

## License

This project is for educational purposes.
