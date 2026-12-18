# Banking System Application 🏦

A complete banking system built with Object-Oriented Programming in Python, featuring multiple account types, customer management, and transaction tracking.

<div align="center">

### Don't want to clone? No problem! Run it instantly:

[![Open in Codespaces](https://img.shields.io/badge/Open%20in-Codespaces-green?style=for-the-badge&logo=github)](https://codespaces.new/sridharchinthaparthi/banking-system-oop)

**Perfect for:**
- 📱 Mobile browsing - Test from your phone!
- ⚡ Quick exploration - No setup required
- 🧪 Experimentation - Fork and modify

</div>

## Features

### Account Management
- **Savings Account**: Interest earning, minimum balance requirement
- **Current Account**: Overdraft facility, transaction charges
- Deposit and withdrawal operations
- Balance inquiry with encapsulation
- Transaction history tracking

### Customer Operations
- Customer registration
- Multiple accounts per customer
- Customer information management

### Banking Services
- Money transfer between accounts
- Interest calculation for savings accounts
- Loan EMI calculator
- Account and transaction reports

### Security Features
- Private balance attribute (encapsulation)
- Validation for all transactions
- Minimum balance enforcement
- Overdraft limit controls

## Technologies Used

- Python 3.10
- Object-Oriented Programming
- Class inheritance and polymorphism
- Encapsulation and abstraction

## Skills Demonstrated

**From Previous Projects:**
- Variables, data types, and control structures
- Functions and recursion
- Data structures (lists, dictionaries)

**New OOP Concepts:**

### Classes and Objects
- `Account` - Base class for all accounts
- `SavingsAccount` - Inherits from Account
- `CurrentAccount` - Inherits from Account
- `Customer` - Manages customer data
- `Bank` - Main banking operations

### Encapsulation
- Private attribute `_balance` for data protection
- Getter method `get_balance()` for controlled access
- Protected data with validation

### Inheritance
- `SavingsAccount` and `CurrentAccount` inherit from `Account`
- Method overriding for specialized behavior
- `super()` to call parent class methods

### Polymorphism
- Different `withdraw()` behavior for different account types
- Overridden `show_details()` method
- Same interface, different implementations

### Abstraction
- Base `Account` class provides common structure
- Specialized classes implement specific features

### Class Methods and Static Methods
- `@classmethod` - `show_bank_info()` for bank-level operations
- `@staticmethod` - `calculate_loan_emi()` for utility functions
- Class variables: `bank_name`, `branch`

### Advanced Concepts
- Constructor `__init__()` for object initialization
- Instance variables vs class variables
- Method overriding
- `isinstance()` for type checking

## Installation

```bash
git clone https://github.com/sridharchinthaparthi/banking-system-oop.git
cd banking-system-oop
```

## Usage

Run the application:

```bash
python bank.py
```

### Step-by-Step Guide:

1. **Register Customer**
   ```
   Customer Name: John Doe
   Phone Number: 9876543210
   ```

2. **Create Account**
   ```
   Customer ID: CUST1
   Account Type: savings
   Initial Deposit: $1000
   ```

3. **Perform Transactions**
   - Deposit money
   - Withdraw money
   - Transfer between accounts
   - Check balance

4. **View Reports**
   - Account details
   - Transaction history
   - All accounts

## Account Types

### Savings Account
- **Interest Rate**: 4.5% per annum
- **Minimum Balance**: $500
- **Features**: Interest earning, minimum balance protection
- **Restriction**: Cannot withdraw below minimum balance

### Current Account
- **Overdraft Limit**: $1000
- **Charges**: $10 per overdraft transaction
- **Features**: Business transactions, overdraft facility
- **No Interest**: No interest on balance

## Example Usage

```
==================================================
MyBank - Main Branch
==================================================
1. Register Customer
2. Create Account
...

Enter choice: 1
Customer Name: Rahul Kumar
Phone Number: 9876543210
Customer Rahul Kumar registered with ID: CUST1

Enter choice: 2
Customer ID: CUST1
Account Type: savings
Initial Deposit: $2000
Savings account created with number: ACC1001

Enter choice: 3
Account Number: ACC1001
Amount to deposit: $500
$500.00 deposited successfully!

Enter choice: 9
Account Number: ACC1001
Interest of $112.50 added!
```

## Class Hierarchy

```
Account (Base Class)
├── SavingsAccount (Child)
│   ├── interest_rate
│   ├── min_balance
│   └── add_interest()
└── CurrentAccount (Child)
    ├── overdraft_limit
    ├── charges
    └── modified withdraw()

Customer
├── cust_id
├── accounts[]
└── add_account()

Bank
├── customers[]
├── accounts[]
├── create_account()
└── transfer_money()
```

## Key OOP Concepts Used

| Concept | Implementation |
|---------|---------------|
| **Encapsulation** | Private `_balance` attribute |
| **Inheritance** | SavingsAccount, CurrentAccount extend Account |
| **Polymorphism** | Different withdraw() implementations |
| **Abstraction** | Account base class structure |
| **Class Method** | `show_bank_info()` with @classmethod |
| **Static Method** | `calculate_loan_emi()` with @staticmethod |
| **Constructor** | `__init__()` in all classes |

## Learning Objectives

This project demonstrates:
- Creating and using classes and objects
- Implementing inheritance hierarchy
- Method overriding and polymorphism
- Data encapsulation and protection
- Using class and static methods
- Building real-world applications with OOP
- Managing relationships between classes

## Limitations

- No data persistence (in-memory only)
- No authentication/password system
- Simple validation
- No database integration
- No GUI interface

## Future Enhancements

- Add database storage (SQLite)
- Implement password authentication
- Add fixed deposit accounts
- Generate PDF statements
- Email notifications
- Transaction limits and alerts
- GUI using Tkinter

## Author

**Sridhar Chinthaparthi**

GitHub: [@sridharchinthaparthi](https://github.com/sridharchinthaparthi)

## License

This project is open source and available under the MIT License.

---


*Built with Python OOP to demonstrate real-world banking system design.*
