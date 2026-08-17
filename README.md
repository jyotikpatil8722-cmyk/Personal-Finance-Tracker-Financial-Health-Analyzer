# Personal Finance Tracker & Financial Health Analyzer

## 📌 Project Overview

**Personal Finance Tracker & Financial Health Analyzer** is a Python-based console application designed to help users understand and analyze their personal finances.

The application collects information about the user's personal profile, monthly income, expenses, savings, and financial goals. It then performs financial calculations and generates a detailed financial analysis report. The project helps users understand their spending patterns, savings rate, expense ratio, and overall financial health.

The application is developed using core Python programming concepts such as variables, user input, arithmetic operations, conditional logic, formatted output, and financial calculations.

## 🎯 Project Objectives

* Track monthly income and expenses.
* Calculate total monthly and annual income.
* Calculate total monthly and annual savings.
* Analyze different categories of expenses.
* Calculate savings and expense ratios.
* Evaluate basic financial health conditions.
* Identify overspending situations.
* Check whether the user has an emergency savings buffer.
* Analyze food and entertainment budget ratios.
* Generate a personalized financial analysis report.

## 🛠️ Technologies Used

* **Programming Language:** Python
* **Concepts Used:** Variables, Data Types, User Input, Arithmetic Operators, Conditional Statements
* **Environment:** Python Console / VS Code / Jupyter-compatible Python environment

## 📊 Features

### 1. Personal Information

The application collects:

* Full Name
* Age
* Monthly Salary
* Savings Account Status
* Main Financial Goal

The project uses this information to create a personalized financial report.

### 2. Income Analysis

The application accepts three major sources of income:

* Main Job Salary
* Side Hustle / Part-Time Income
* Other Income such as investments or gifts

It calculates:

* Total Monthly Income
* Projected Annual Income

The total income is calculated by adding all income sources, while annual income is projected over 12 months.

### 3. Expense Tracking

The application tracks expenses across multiple categories:

* Rent / Mortgage
* Food & Groceries
* Transportation
* Entertainment
* Utilities
* Miscellaneous Expenses

It then calculates the user's total monthly expenses.

### 4. Savings Analysis

The application calculates:

* Monthly Savings
* Projected Annual Savings
* Savings Rate
* Expense Ratio

Monthly savings are calculated as:

```text
Monthly Savings = Total Income - Total Expenses
```

Annual savings are projected by multiplying monthly savings by 12.

### 5. Expense Percentage Analysis

The application calculates the percentage contribution of each expense category to total expenses.

For example:

```text
Rent Percentage
Food Percentage
Transport Percentage
Entertainment Percentage
Utilities Percentage
Miscellaneous Percentage
```

This helps users identify which categories consume the largest portion of their spending.

### 6. Financial Health Check

The project performs a basic financial health assessment using conditions such as:

* Whether the user is saving money
* Whether the user is overspending
* Whether the user has an emergency buffer
* Whether the user is a high-income earner
* Whether entertainment spending is relatively high

These checks are implemented using Python conditional expressions.

### 7. Financial Ratios

The application calculates several financial ratios:

* Debt-to-Income Ratio
* Food Budget Ratio
* Entertainment Budget Ratio

These ratios provide additional insight into how income is distributed across different financial categories.

## 📋 Generated Financial Report

After collecting all required information and performing the calculations, the application generates a structured financial analysis report containing:

* User Profile
* Income Breakdown
* Expense Breakdown
* Savings Analysis
* Financial Health Check
* Financial Ratios
* Personalized Project Summary

The report displays both numerical values and percentages for easier understanding.

## 🔄 Project Workflow

```text
Start
  ↓
Enter Personal Information
  ↓
Enter Income Details
  ↓
Enter Expense Details
  ↓
Calculate Total Income
  ↓
Calculate Total Expenses
  ↓
Calculate Savings
  ↓
Calculate Financial Ratios
  ↓
Perform Financial Health Check
  ↓
Generate Financial Analysis Report
  ↓
Display Project Summary
  ↓
End
```

## 🧮 Key Calculations

### Total Income

```text
Total Income = Main Salary + Side Income + Other Income
```

### Annual Income

```text
Annual Income = Total Monthly Income × 12
```

### Monthly Savings

```text
Monthly Savings = Total Income - Total Expenses
```

### Annual Savings

```text
Annual Savings = Monthly Savings × 12
```

### Savings Rate

```text
Savings Rate = (Monthly Savings / Total Income) × 100
```

### Expense Ratio

```text
Expense Ratio = (Total Expenses / Total Income) × 100
```

The corresponding calculations are implemented directly in the Python program.

## 💡 Example Output

```text
============================================================
             FINANCIAL ANALYSIS REPORT
============================================================

👤 USER PROFILE:
Name: John
Age: 25 years old
Has Savings Account: yes
Financial Goal: Buy a car

💰 INCOME BREAKDOWN:
Main Salary: $3,000.00
Side Income: $500.00
Other Income: $200.00
Total Monthly Income: $3,700.00
Projected Annual Income: $44,400.00

💸 EXPENSE BREAKDOWN:
Rent: $1,000.00
Food: $400.00
Transport: $200.00
Entertainment: $150.00
Utilities: $200.00
Miscellaneous: $150.00

Total Monthly Expenses: $2,100.00

💰 SAVINGS ANALYSIS:
Monthly Savings: $1,600.00
Projected Annual Savings: $19,200.00
Savings Rate: 43.2%
Expense Ratio: 56.8%
```

*The values above are only an example; actual output depends on the user's input.*

## 🚀 How to Run the Project

### Step 1: Install Python

Make sure Python is installed on your system.

Check the installation:

```bash
python --version
```

### Step 2: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 3: Navigate to the Project Folder

```bash
cd personal-finance-tracker
```

### Step 4: Run the Python Program

```bash
python "finance tracker.py"
```

### Step 5: Enter Your Financial Information

Follow the prompts displayed in the terminal and enter your:

* Personal information
* Income details
* Expense details
* Financial goal

The program will automatically calculate and display the financial analysis report.

## 📁 Project Structure

```text
Personal-Finance-Tracker/
│
├── finance tracker.py
│
└── README.md
```

## 🎓 Learning Outcomes

This project demonstrates practical understanding of:

* Python variables
* Data types
* User input
* Type conversion
* Arithmetic operations
* Conditional expressions
* Financial calculations
* Percentage calculations
* Formatted output
* Basic problem-solving
* Console-based application development

## 🔮 Future Enhancements

The project can be extended with:

* Monthly transaction history
* CSV/Excel data storage
* Graphical dashboard
* Expense visualization
* Budget recommendations
* Savings goals tracking
* Multiple-user support
* Database integration
* Login and authentication
* Python GUI using Tkinter
* Web application using Flask
* Interactive charts and financial reports

## 👨‍💻 Author

**J. Patil**

**Role:** Data Analyst / Python Developer

## 📄 License

This project is created for educational and portfolio purposes.
