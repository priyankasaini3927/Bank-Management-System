# 🏦 Bank Management System

A console-based **Bank Management System** developed using C programming. The application allows users to create bank accounts, deposit money, withdraw funds, and check account balances through an interactive menu-driven interface.

The project demonstrates the practical implementation of C programming concepts, including structures, functions, pointers, conditional statements, and binary file handling.

## 📌 Overview

The Bank Management System provides a simple approach to performing basic banking operations.

It uses C structures to organize account information and binary file handling to store and update account records, allowing data to persist between program executions.

The primary objective of this project is to apply fundamental C programming concepts to a real-world banking scenario.

## ✨ Key Features

- **Create Account:** Create a new bank account by entering the account holder's name and account number.
- **Deposit Money:** Deposit money into an existing account.
- **Withdraw Money:** Withdraw money while checking for sufficient account balance.
- **Check Balance:** Retrieve the current balance using an account number.
- **Account Search:** Locate account records using account numbers.
- **Data Persistence:** Store and retrieve account information using binary file handling.
- **Menu-Driven Interface:** Navigate through banking operations using a simple console menu.

## 📸 Application Screenshot
<img width="428" height="600" alt="image" src="https://github.com/user-attachments/assets/a31de909-3145-46d4-a3c8-ce788da5d7e4" />


## ⚙️ How It Works

The application follows a simple workflow:

1. Launch the application.
2. Select an operation from the main menu.
3. Enter the required account information.
4. Perform the selected banking operation.
5. Update account records in the binary file.
6. Continue performing operations or exit the application.

## 💰 Banking Operations

### 1. Create New Account

- Enter the account holder's name.
- Provide an account number.
- Initialize the account balance.
- Store account information in the data file.

### 2. Deposit Money

- Enter the account number.
- Specify the deposit amount.
- Update the existing account balance.
- Save the updated record.

### 3. Withdraw Money

- Enter the account number.
- Specify the withdrawal amount.
- Check whether sufficient balance is available.
- Update the account balance after a successful withdrawal.

### 4. Check Account Balance

- Enter the account number.
- Search for the corresponding account.
- Display the current account balance.

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| C Programming | Core application development |
| Structures | Managing account information |
| Functions | Modular program organization |
| Pointers | File and memory operations |
| Conditional Statements | Banking operation logic |
| Switch-Case | Menu-driven navigation |
| File Handling | Account data management |
| Binary Files | Persistent record storage |

## 📁 Project Structure

```text
Bank-Management-System/
│
├── README.md
├── Bank_management_system.c
│
└── screenshots/
    ├── main-menu.png
    ├── account-creation.png
    └── transactions.png
```

**Generated at Runtime:**

```text
account.dat
```

This binary file stores account information, including account holder details, account number, and account balance.

## 🚀 Getting Started

### Prerequisites

Before running the application, ensure that you have:

- GCC compiler or any compatible C compiler.
- A terminal or command-line interface.
- Windows, Linux, or macOS.

### 1. Clone the Repository

```bash
git clone https://github.com/priyankasaini3927/Bank-Management-System.git
```

### 2. Navigate to the Project Directory

```bash
cd Bank-Management-System
```

### 3. Compile the Program

Using GCC:

```bash
gcc Bank_management_system.c -o bank
```

### 4. Run the Application

**Windows:**

```bash
bank.exe
```

**Linux / macOS:**

```bash
./bank
```

## 💻 Application Menu

The application provides the following banking operations:

| Option | Operation |
|---|---|
| 1 | Check Account Balance |
| 2 | Deposit Money |
| 3 | Withdraw Money |
| 4 | Create New Account |
| 5 | Exit |

Select the desired option and follow the instructions displayed in the terminal.

## 💾 Data Persistence

The application uses C binary file handling to store and update account records.

The following standard library functions are used:

- `fopen()` – Opens or creates the account data file.
- `fwrite()` – Writes account records into the file.
- `fread()` – Reads existing account records.
- `fseek()` – Moves the file pointer to update existing records.
- `fclose()` – Closes the file after operations.

**Data File:** `account.dat`

Binary file handling allows account information to remain available between program executions.

## 📚 C Programming Concepts Implemented

This project demonstrates practical implementation of:

- User-defined structures (`struct`).
- Functions and function declarations.
- Arrays and character strings.
- Pointers and file pointers.
- Loops and conditional statements.
- Switch-case statements.
- Searching records using account numbers.
- Binary file operations.
- File pointer manipulation.
- Modular programming.

## 🔮 Future Improvements

Potential enhancements for future versions include:

- Account authentication using PIN or password.
- Improved input validation and error handling.
- Duplicate account number detection.
- Transaction history management.
- Support for multiple account types.
- Account holder details modification.
- Improved user interface.
- Database integration for scalable data management.

## 🎯 Learning Outcomes

Developing this project provided practical experience in:

- Applying C programming concepts to a real-world banking scenario.
- Designing menu-driven console applications.
- Managing structured account information.
- Implementing basic banking operations.
- Understanding binary file handling.
- Reading, writing, and updating records in files.
- Organizing programs using functions.

## 👩‍💻 Author

**Priyanka Saini**

B.Tech – Artificial Intelligence & Data Science

GitHub: [@priyankasaini3927](https://github.com/priyankasaini3927)

---

⭐ If you find this project useful, consider giving the repository a star!

**Note:** This project is developed for educational purposes.
