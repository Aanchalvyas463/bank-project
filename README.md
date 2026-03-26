# 🏦 Bank Management System (CLI-Based)

## 📌 Project Overview

This is a **Command-Line Bank Management System** built using **core Python concepts**.
The project simulates basic banking operations such as account creation, deposits, withdrawals, and transaction tracking — without using any external libraries.

The main goal of this project is to demonstrate:

* Real-world application of **Python + OOP**
* Understanding of **project structure**
* Working with **file handling for data persistence**
* Building a **modular and scalable system**

---

## 🚀 Features

### ✅ Core Functionalities

* Create a new bank account
* Deposit money
* Withdraw money
* Check account balance

### 📊 Intermediate Features

* Transaction history stored in file
* Multiple user account handling
* Data persistence using `.txt` files

---

## 🏗️ Project Structure

```
bank_project/
│── main.py              # Entry point (User Interface)
│── bank.py              # Core system logic
│── account.py           # Account class (OOP)
│── file_handler.py      # File operations (read/write)
│── utils.py             # Helper functions
│── data/
│    ├── users.txt       # Stores user data
│    ├── transactions.txt# Stores transaction history
│── venv/                # Virtual environment (ignored in Git)
│── __pycache__/         # Python cache files (auto-generated)
│── requirements.txt     # Project dependencies
│── .gitignore           # Files to ignore in Git
```

---

## 🔄 Project Flow

```
User Input → main.py → bank.py → account.py → file_handler.py → File Storage
```

### Example:

* User selects **Deposit**
* `main.py` takes input
* `bank.py` processes logic
* `account.py` updates balance
* `file_handler.py` stores transaction

---

## 🧠 Concepts Used

* **Core Python**

  * Functions
  * Loops & Conditionals
  * Exception Handling

* **Object-Oriented Programming (OOP)**

  * Classes & Objects
  * Encapsulation
  * Method interaction

* **File Handling**

  * Read/Write operations
  * Data persistence

* **Modular Programming**

  * Multiple file interaction using imports

---

## ⚙️ Setup Instructions (Windows)

### 1. Clone the Repository

```
git clone https://github.com/your-username/bank-project.git
cd bank-project
```

### 2. Create Virtual Environment

```
python -m venv venv
```

### 3. Activate Environment

```
venv\Scripts\activate
```

### 4. Run the Project

```
python main.py
```

---

## 📂 Data Storage

* `users.txt` → Stores account details
* `transactions.txt` → Stores deposit/withdraw history

---

## 🛠️ Future Improvements

* Add login system (username/password)
* Update balance in file after every transaction
* Transfer money between accounts
* Add GUI (Tkinter / Web)
* Replace text files with database (MySQL)

---

## 🎯 Learning Outcome

This project helps in understanding:

* How real-world applications are structured
* How different modules interact
* How data flows through a system
* How to manage and organize code professionally

---

## 📌 Author

**Your Name**

---

## ⭐ If you found this project useful

Give it a ⭐ on GitHub!
