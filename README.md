# 🎓 Smart BECE School Selector Ghana

![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)
![Version](https://img.shields.io/badge/Version-1.0.0-orange)
![Node](https://img.shields.io/badge/Node-14+-green)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-brightgreen)

A comprehensive, full-stack web application helping Ghanaian BECE (Basic Education Certificate Examination) students intelligently select senior high schools (SHS) with AI-powered recommendations, secure payment integration, and an admin dashboard.

**Live Demo**: [Coming Soon - Deploy Instructions Below]

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Environment Setup](#-environment-setup)
- [Database Setup](#-database-setup)
- [Running Locally](#-running-locally)
- [API Documentation](#-api-documentation)
- [Deployment Guide](#-deployment-guide)
- [Paystack Integration](#-paystack-integration)
- [Admin Panel](#-admin-panel)
- [Validation Rules](#-validation-rules)
- [Security Features](#-security-features)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [Support](#-support)
- [License](#-license)
- [Author](#-author)

---

## ✨ Features

### 🔐 **Authentication System**
- ✅ User registration (Sign Up) with validation
- ✅ Secure login with JWT tokens
- ✅ Password hashing with Bcryptjs
- ✅ Session management
- ✅ Token expiration (7 days)
- ✅ Logout functionality
- ✅ Remember me option

### 🏫 **School Management**
- ✅ Browse 20+ Ghanaian schools
- ✅ Filter by region, category (A/B/C), type (General/STEM/TVET)
- ✅ Search functionality
- ✅ Detailed school information
- ✅ Boarding/Day availability
- ✅ Cutoff score information

### 📝 **Smart School Selection**
- ✅ Select exactly 7 schools
- ✅ Real-time validation
- ✅ Category constraints (Max 1 A, Max 2 B)
- ✅ Boarding/Day requirements (Min 3 Boarding, Min 2 Day)
- ✅ Beautiful UI with animations
- ✅ Drag-and-drop reordering
- ✅ Undo/Clear functions

### 💰 **Paystack Payment Integration**
- ✅ Secure payment gateway
- ✅ ₵10 (10 Ghana Cedis) payment
- ✅ Payment verification
- ✅ Payment history tracking
- ✅ Transaction records
- ✅ Payment status checks

### 🤖 **Premium Features (After Payment)**
- ✅ AI-powered school recommendations
- ✅ Placement probability calculation
- ✅ PDF report generation
- ✅ Selection history
- ✅ Detailed insights dashboard
- ✅ Placement predictions

### 👨‍💼 **Admin Dashboard**
- ✅ Add/Edit/Delete schools
- ✅ Manage school categories
- ✅ View all users
- ✅ View payment records
- ✅ Delete user accounts
- ✅ Dashboard statistics
- ✅ Revenue tracking

### 🎨 **Modern UI/UX**
- ✅ Glassmorphism design
- ✅ Dark mode toggle
- ✅ Ghana-themed colors (Red, Yellow, Green)
- ✅ Smooth animations
- ✅ Responsive design (Mobile, Tablet, Desktop)
- ✅ Loading states
- ✅ Success/Error notifications

### 🔒 **Security Features**
- ✅ JWT authentication
- ✅ Password hashing (Bcryptjs)
- ✅ Input validation & sanitization
- ✅ Rate limiting
- ✅ CORS protection
- ✅ Helmet security headers
- ✅ MongoDB injection prevention
- ✅ HTTPS ready

---

## 🛠 Tech Stack

### **Backend**
| Technology | Purpose | Version |
|-----------|---------|---------|
| Node.js | Runtime | 14+ |
| Express.js | Web Framework | 4.18+ |
| MongoDB | Database | 4.0+ |
| Mongoose | ODM | 7.0+ |
| JWT | Authentication | 9.0+ |
| Bcryptjs | Password Hashing | 2.4+ |
| Axios | HTTP Client | 1.4+ |
| Paystack API | Payment Processing | Latest |

### **Frontend**
| Technology | Purpose |
|-----------|---------|
| HTML5 | Structure |
| CSS3 | Styling (Glassmorphism) |
| JavaScript (Vanilla) | Interactivity |
| Axios | API Calls |
| Local Storage | Client Storage |

### **Deployment**
| Service | Purpose |
|---------|---------|
| Render/Railway | Backend Hosting |
| Vercel/Netlify | Frontend Hosting |
| MongoDB Atlas | Cloud Database |
| Paystack | Payment Gateway |

---

## 📁 Project Structure

