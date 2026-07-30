# 🖥️ DormOS – Smart Computer Lab Monitoring & Exam Management System

> An Operating Systems based distributed computer lab management system that enables real-time monitoring, remote administration, and secure examination management.

![Status](https://img.shields.io/badge/Status-In%20Development-blue)
![OS](https://img.shields.io/badge/Operating%20System-Windows-success)
![Language](https://img.shields.io/badge/Client-C%2B%2B-blue)
![Backend](https://img.shields.io/badge/Backend-Node.js-green)
![Frontend](https://img.shields.io/badge/Frontend-React-61DAFB)

---

## 📌 Overview

DormOS is a distributed Operating Systems project designed for computer laboratories in educational institutions.

It consists of a lightweight client running on every computer, a centralized server, and an admin dashboard. The client communicates directly with the operating system to monitor processes, memory usage, CPU utilization, USB devices, and execute administrative commands.

The primary objective is to simplify lab management while demonstrating practical Operating Systems concepts such as Process Management, Memory Management, Device Management, Threads, System Calls, and Protection & Security.

---

## 🚀 Features

### 📊 Live Resource Monitoring
- Monitor CPU usage
- Monitor RAM usage
- View running processes
- Track computer status (Online / Offline)

### ⚙️ Process Management
- View active processes
- Detect resource-intensive applications
- Remotely terminate selected processes

### 🔌 USB Detection
- Detect USB insertion/removal
- Generate real-time alerts
- Maintain USB activity logs

### 🖥️ Remote Administration
- Shutdown remote computer
- Restart remote computer

### 📡 Real-Time Dashboard
- Live monitoring of all connected computers
- Instant alerts
- Computer health overview

### 🎓 Secure Exam Mode
- Start/Stop exam mode remotely
- Detect unauthorized applications
- Detect when the exam application loses focus
- Detect USB usage during examination
- Send real-time alerts to the administrator

---

# 🏗️ System Architecture

```
                Admin Dashboard

                      │

               Node.js Server

                      │

        ┌─────────────┼─────────────┐

        │             │             │

    DormOS Client DormOS Client DormOS Client

      PC-01          PC-02          PC-03

        │             │             │

        Windows Operating System
```

---

# 💻 Tech Stack

## Client
- C++
- Windows API
- Multithreading

## Backend
- Node.js
- Express.js
- WebSocket

## Database
- PostgreSQL

## Frontend
- React
- Tailwind CSS

---

# 📚 Operating Systems Concepts Used

| Feature | Operating Systems Concept |
|----------|--------------------------|
| Live CPU Monitoring | CPU Scheduling |
| RAM Monitoring | Memory Management |
| Running Processes | Process Management |
| Kill Process | Process Control |
| USB Detection | Device Management |
| Remote Shutdown | System Calls |
| Background Monitoring | Multithreading |
| Exam Mode | Protection & Security |
| Real-time Communication | Inter-Process & Network Communication |

---

# 📁 Project Structure

```
DormOS
│
├── client/          # C++ Windows Client
│
├── server/          # Node.js Backend
│
├── dashboard/       # React Dashboard
│
├── database/        # Database Schema
│
├── docs/            # Documentation
│
└── README.md
```

---

# 🎯 Project Goals

- Build a practical Operating Systems application.
- Demonstrate real-world usage of OS concepts.
- Simplify computer lab administration.
- Improve examination security.
- Provide a scalable architecture for multiple laboratories.

---

# 🛣️ Development Roadmap

- [x] Project Planning
- [ ] Client Architecture
- [ ] CPU Monitoring
- [ ] RAM Monitoring
- [ ] Process Monitoring
- [ ] USB Detection
- [ ] Remote Shutdown / Restart
- [ ] Dashboard UI
- [ ] Real-Time Communication
- [ ] Exam Mode
- [ ] Testing & Deployment

---

# 👨‍💻 Team

**Project:** DormOS

Developed as an Operating Systems Project (PBL).

---

## ⭐ Future Enhancements

- Screen Monitoring
- Remote File Distribution
- Software Deployment
- Computer Health Prediction
- Detailed Analytics Dashboard
- Cross-platform Support

---

## 📄 License

This project is developed for educational purposes.
