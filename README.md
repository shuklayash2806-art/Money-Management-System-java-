# 💰 Money Management System (Java)

A **console-based Money Management System** built using **Java** and **Object-Oriented Programming (OOP)** principles.  
This application allows users to track income, expenses, view balances, and generate detailed financial reports.

---

## 📌 Features

- Add **Income** with categorized types
- Add **Expenses** with categorized types
- View **current balance**
- Generate a **detailed financial report**
- Input validation for safe and correct data entry
- Dynamic storage using arrays (auto-resizing)

---

## 🧠 OOP Concepts Used

- **Inheritance**
  - `Income` and `Expense` classes extend the `Transaction` class
- **Encapsulation**
  - Data is accessed using getter methods
- **Polymorphism**
  - Overridden `getCategory()` method
- **Separation of Concerns**
  - `TransactionManager` handles data
  - `ReportGenerator` handles reporting

---
MoneyManagementSystem.java
│
├── MoneyManagementSystem // Main class (menu & user input)
├── Transaction // Parent class
├── Income // Child class
├── Expense // Child class
├── TransactionManager // Handles income & expense logic
└── ReportGenerator // Generates detailed reports

---

## 🚀 How to Run

### Prerequisites
- Java JDK (8 or higher)
- Command line / Terminal

### Steps
```bash
javac MoneyManagementSystem.java
java MoneyManagementSystem

📋 Menu Options
1. Add Income
2. Add Expense
3. View Balance
4. View Detailed Report
5. Exit

DETAILED FINANCIAL REPORT

INCOME TRANSACTIONS
1. Type: Salary | Amount: 50000 | Category: Income

EXPENSE TRANSACTIONS
1. Type: Food | Amount: 5000 | Category: Expense

SUMMARY
Total Income   : 50000
Total Expense  : 5000
Final Balance  : 45000

## 🏗️ Project Structure

