# 🏥 Healthcare Management System

A full-stack Healthcare Management System built using Laravel to manage patients, doctors, and appointments efficiently. This system provides an easy-to-use interface for users and an admin panel for complete system control.

---

## 🚀 Features

- 👤 Patient Management System  
- 👨‍⚕️ Doctor Dashboard  
- 📅 Appointment Booking System  
- 🛠️ Admin Panel  
- 🔐 Secure Authentication System  
- 📱 Fully Responsive Design  

---

## 🛠️ Tech Stack

- **Backend:** Laravel (PHP)  
- **Frontend:** HTML, CSS, JavaScript  
- **Styling:** Bootstrap, Tailwind CSS  
- **Database:** MySQL  

---

## 👨‍💻 My Role

Team project. I worked on the patient side:

- Home page and Learn More page
- Doctor search by specialist and city
- Appointment booking with a doctor availability check
- Profile update, password change and settings
- Logout and account deletion  

---

## 📂 Project Links

- 🔗 GitHub Repository: https://github.com/aalishbaifftikhar/HealthCare-Management

- 🎥 Project Demo: [Watch the demo video](https://drive.google.com/file/d/1ZK6EXV6CuEnNhQWvKzz2Jlo8ySU3eI5S/view?usp=drive_link)

---

## 📸 Screenshots

### 🏠 Homepage
![Homepage](https://raw.githubusercontent.com/aalishbaifftikhar/Laravelproject/ebf000478f291c298da4c857023657bd46f6af00/Screenshot%202026-04-30%20130844.png)

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally:

```bash
git clone https://github.com/aalishbaifftikhar/HealthCare-Management.git
cd HealthCare-Management

# Install dependencies
composer install

# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Run migrations
php artisan migrate

# Start development server
php artisan serve
