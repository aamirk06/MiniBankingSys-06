
# Mini Banking System

A simple, menu-driven banking application developed using Python. This project simulates basic banking operations such as account creation, deposits, withdrawals, and transaction tracking.

## 📌 Project Overview

The Mini Banking System is a beginner-friendly Python project designed to demonstrate core programming concepts, functions, data structures, input validation, and exception handling.

It uses a Python list as a simulated database to store account information and transaction records.

## ✨ Features

- **Account Creation:** Create a new account with an initial balance.
- **Deposit:** Add money to an existing account.
- **Withdrawal:** Withdraw money while checking the available balance.
- **Transaction Tracking:** Maintain a history of deposits and withdrawals.
- **Account Search:** Find accounts using the account holder's name.
- **Account Summary:** Display account details, current balance, and transaction history.
- **Error Handling:** Handle invalid amounts, duplicate accounts, missing accounts, and insufficient funds.

## 🛠️ Technologies Used

- Python 3
- Python Lists and Dictionaries
- Functions
- Exception Handling
- Basic Data Structures

## 📂 Project Structure

```text
Mini-Banking-System/
│
├── banking_system.py
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Mini-Banking-System.git
```

### 2. Navigate to the Project Directory

```bash
cd Mini-Banking-System
```

### 3. Run the Python Application

```bash
python banking_system.py
```

## 💻 Example Operations

The application demonstrates the following operations:

```python
create_account("Baraa", 1000)

deposit("Baraa", 200)

withdraw("Baraa", 150)

show_account("Baraa")
```

### Expected Account Summary

```text
Account Summary for Baraa
Current Balance: $1050

Transactions:
- Deposit : $200
- Withdrawal : $150
```

The project also tests insufficient funds by attempting a withdrawal greater than the available balance.

## 🧠 Python Concepts Demonstrated

- Function creation and reusability
- Lists and dictionaries
- Searching and retrieving records
- Conditional statements and loops
- Exception handling using try-except
- Input validation
- Basic transaction management

## 🚀 Future Improvements

- Add a menu-driven user interface.
- Generate unique account numbers.
- Store account information using file handling.
- Integrate SQLite or MySQL database.
- Add secure user authentication.
- Add transaction dates and timestamps.

## 👨‍💻 Author

**Aamir Khan**

- GitHub: https://github.com/aamirk06
- LinkedIn: https://linkedin.com/in/aamir-khan-315b3a27a/

---

⭐ If you find this project useful, feel free to explore the code and suggest improvements.
