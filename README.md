# 🏦 Mini Banking System

A simple command-line-based **Mini Banking System** developed using Python. This project allows users to create bank accounts, deposit money, withdraw money, track transactions, and view account summaries.

It demonstrates core Python programming concepts such as functions, dictionaries, lists, exception handling, loops, conditional statements, and user input.

## 🚀 Features

- **Account Creation:** Create a new bank account with an initial balance.
- **Deposit Money:** Deposit money into an existing account.
- **Withdraw Money:** Withdraw money with an insufficient-balance check.
- **Transaction Tracking:** Maintain a history of deposits and withdrawals.
- **Account Summary:** Display account holder details, current balance, and transaction history.
- **Input Validation:** Handle invalid amounts and duplicate accounts.
- **Error Handling:** Use exception handling to manage errors gracefully.

## 🛠️ Technologies Used

- Python 3
- Built-in Python Functions
- Lists and Dictionaries
- Exception Handling
- Conditional Statements
- Loops

## 📂 Project Structure

```text
Mini-Banking-System/
│
├── mini_banking_system.py
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Mini-Banking-System
```

### 3. Run the Python Program

```bash
python mini_banking_system.py
```

## 💻 How to Use

After running the program, follow the instructions displayed in the terminal.

**Step 1: Create an Account**

Enter the account holder's name and initial balance.

**Step 2: Choose an Operation**

The banking system provides four options:

```text
===== MINI BANKING SYSTEM =====

1. Deposit
2. Withdraw
3. Account Summary
4. Exit

Enter your choice:
```

**Step 3: Perform Transactions**

- Select 1 to deposit money.
- Select 2 to withdraw money.
- Select 3 to view account details and transaction history.
- Select 4 to exit the application.

## 📊 Sample Output

```text
===== MINI BANKING SYSTEM =====

Enter account holder name: Aamir
Enter initial balance: 5000

Account created successfully!

1. Deposit
2. Withdraw
3. Account Summary
4. Exit

Enter your choice: 1
Enter deposit amount: 2000

Deposit successful!
Updated Balance: 7000.0

Enter your choice: 2
Enter withdrawal amount: 1000

Withdrawal successful!
Updated Balance: 6000.0

Enter your choice: 3

Account Summary for Aamir
Current Balance: $6000.0

Transactions:
- Deposit : $2000.0
- Withdrawal : $1000.0
```

## 🧠 Concepts Learned

Through this project, I practiced:

- Writing reusable Python functions.
- Managing data using lists and dictionaries.
- Implementing CRUD-style operations in memory.
- Validating user input.
- Handling exceptions using `try-except`.
- Managing transaction records.
- Applying logical conditions and loops.

## 🔮 Future Enhancements

- Add unique account numbers.
- Implement PIN-based authentication.
- Integrate SQLite for permanent data storage.
- Add transaction IDs and timestamps.
- Develop a graphical user interface using Flask.
- Add account search and management features.

## ⚠️ Limitations

This is a beginner-level educational project. It uses an in-memory Python list for storing account information. Account data is lost when the program terminates. It is not intended for real financial transactions.

## 👨‍💻 Author

**Aamir Khan**

B.Tech Computer Science and Engineering

Galgotias University

## ⭐ Support

If you find this project useful, consider giving the repository a star!

---

**Developed with ❤️ using Python.**

- GitHub: https://github.com/aamirk06
- LinkedIn: https://linkedin.com/in/aamir-khan-315b3a27a/

---

⭐ If you find this project useful, feel free to explore the code and suggest improvements.
