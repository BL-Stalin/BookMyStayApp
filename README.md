# 🏨 BookMyStayApp

A Java-based Hotel Reservation Management System developed using clean architecture principles and a feature-driven Git workflow. This project simulates a real-world hotel booking lifecycle, covering room inventory management, reservation processing, room allocation, add-on services, cancellation handling, and audit reporting.

![Java](https://img.shields.io/badge/Java-17+-orange?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Layered-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Git Workflow](https://img.shields.io/badge/Git-Feature_Branch_Workflow-red?style=for-the-badge)

---

## 🌟 Project Overview

BookMyStayApp is a console-based hotel booking application built entirely in Java without external frameworks. The application follows a layered architecture approach and demonstrates key software engineering concepts such as:

* 🏢 Room Inventory Management
* 🔎 Room Search & Availability Tracking
* 📅 First-Come-First-Served Reservation Processing
* 🛏️ Automated Room Allocation
* 🎁 Add-on Service Management
* 📊 Booking History & Audit Reporting
* 🔄 Feature-Based Git Development Workflow

The system is designed to showcase object-oriented programming, interface-driven development, clean code practices, and effective branch management strategies.

---

## 🚀 Getting Started

### Prerequisites

* Java 17 or higher
* IntelliJ IDEA / Eclipse / VS Code
* Git

### Clone Repository

```bash
git clone https://github.com/BL-Stalin/BookMyStayApp.git
cd BookMyStayApp
git checkout dev
```

### Compile & Run

```bash
cd BookMyStay/src

javac -d . com/bookmystay/BookMyStayApplication.java controller/*.java dto/*.java exception/*.java model/*.java service/*.java

java com.bookmystay.BookMyStayApplication
```

---

## 🛠️ Tech Stack

| Technology            | Description                              |
| --------------------- | ---------------------------------------- |
| Java 17+              | Core Programming Language                |
| Collections Framework | Queue, HashMap, HashSet, ArrayList       |
| OOP                   | Encapsulation, Abstraction, Polymorphism |
| UUID                  | Unique Room Allocation                   |
| LocalDateTime         | Reservation Timestamp Tracking           |
| Git & GitHub          | Version Control & Collaboration          |

---

## 🌿 Git Workflow

This project follows a Feature Branch Workflow:

```text
feature/*  →  dev  →  main
```

* `main` → Stable Production Branch
* `dev` → Integration Branch
* `feature/*` → Individual Use Case Development

---

## 📚 Learning Outcomes

This project demonstrates practical experience with:

* Layered Architecture
* Interface Segregation
* Service-Oriented Design
* FCFS Queue Processing
* Exception Handling
* Collection Framework Usage
* Git Branching Strategy
* Clean Code Principles

---

## 👨‍💻 Developer

**Stalin Gunasekaran**

🔗 GitHub: https://github.com/BL-Stalin

📧 Email: [stalin.gunasekaran@bridgelabz.com](mailto:stalin.gunasekaran@bridgelabz.com)

---

### ⭐ Support

If you found this project helpful or interesting, consider giving it a star on GitHub.
