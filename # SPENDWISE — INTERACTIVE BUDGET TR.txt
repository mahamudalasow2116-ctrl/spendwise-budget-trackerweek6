# SPENDWISE — INTERACTIVE BUDGET TRACKER

**Assignment:** Make SpendWise Interactive  
**Student:** Mahamud Abdi  
**Project Name:** SpendWise_Interactive_Budget_Tracker  
**GitHub Repository:** spendwise-budget-tracker  
**Currency:** Kenyan Shillings (KSh)

---

# FILE 1: index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SpendWise | Interactive Budget Tracker</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header class="header">
        <div>
            <h1>SpendWise</h1>
            <p>Take control of your money. Spend wisely. Save smarter.</p>
        </div>
    </header>

    <main class="container">

        <section class="welcome">
            <h2>Personal Budget Dashboard</h2>
            <p>Track your expenses and manage your monthly budget.</p>
        </section>

        <!-- Budget Section -->
        <section class="budget-section">
            <h2>Set Your Monthly Budget</h2>

            <form id="budgetForm">
                <label for="budgetInput">Monthly Budget (KSh)</label>

                <input
                    type="number"
                    id="budgetInput"
                    placeholder="Enter your monthly budget"
                    min="0"
                    step="0.01"
                    required
                >

                <button type="submit">Set Budget</button>
            </form>
        </section>

        <!-- Dashboard Summary -->
        <section class="summary">

            <div class="card">
                <h3>Total Budget</h3>
                <p id="totalBudget">KSh 0.00</p>
            </div>

            <div class="card">
                <h3>Total Expenses</h3>
                <p id="totalExpenses">KSh 0.00</p>
            </div>

            <div class="card">
                <h3>Remaining Balance</h3>
                <p id="remainingBalance">KSh 0.00</p>
            </div>

        </section>

        <!-- Budget Feedback -->
        <section class="feedback">
            <h3>Budget Status</h3>
            <p id="budgetStatus">Set your budget to get started.</p>
        </section>

        <!-- Add Expense -->
        <section class="expense-section">

            <h2>Add New Expense</h2>

            <form id="expenseForm">

                <label for="expenseName">Expense Name</label>
                <input
                    type="text"
                    id="expenseName"
                    placeholder="e.g. Groceries"
                    required
                >

                <label for="expenseCategory">Category</label>
                <select id="expenseCategory" required>
                    <option value="">Choose a category</option>
                    <option value="Food">Food</option>
                    <option value="Transport">Transport</option>
                    <option value="Rent">Rent</option>
                    <option value="Utilities">Utilities</option>
                    <option value="Entertainment">Entertainment</option>
                    <option value="Savings">Savings</option>
                    <option value="Other">Other</option>
                </select>

                <label for="expenseAmount">Amount (KSh)</label>
                <input
                    type="number"
                    id="expenseAmount"
                    placeholder="Enter amount"
                    min="0.01"
                    step="0.01"
                    required
                >

                <button type="submit">Add Expense</button>

            </form>

        </section>

        <!-- Expense Records -->
        <section class="records">

            <h2>Expense Records</h2>

            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>Expense</th>
                            <th>Category</th>
                            <th>Amount</th>
                            <th>Action</th>
                        </tr>
                    </thead>

                    <tbody id="expenseList">
                        <tr>
                            <td colspan="4">No expenses recorded yet.</td>
                        </tr>
                    </tbody>

                </table>
            </div>

        </section>

        <button id="clearButton" class="clear-button">
            Clear All Expenses
        </button>

    </main>

    <footer>
        <p>&copy; 2026 SpendWise Budget Tracker. All rights reserved.</p>
    </footer>

    <script src="script.js"></script>

</body>
</html>
```

---

# FILE 2: style.css

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f4f7f6;
    color: #24332e;
    line-height: 1.6;
}

.header {
    background: #123b32;
    color: white;
    padding: 30px 20px;
    text-align: center;
}

.header h1 {
    font-size: 36px;
    margin-bottom: 5px;
}

.container {
    max-width: 1100px;
    margin: 30px auto;
    padding: 20px;
}

.welcome,
.budget-section,
.feedback,
.expense-section,
.records {
    background: white;
    padding: 25px;
    border-radius: 12px;
    margin-bottom: 25px;
    box-shadow: 0 3px 12px rgba(0, 0, 0, 0.05);
}

h2 {
    margin-bottom: 15px;
}

.summary {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-bottom: 25px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 12px;
    text-align: center;
    box-shadow: 0 3px 12px rgba(0, 0, 0, 0.05);
}

.card h3 {
    color: #16845e;
    margin-bottom: 10px;
}

.card p {
    font-size: 22px;
    font-weight: bold;
}

form {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

label {
    font-weight: bold;
}

input,
select {
    width: 100%;
    padding: 12px;
    border: 1px solid #ccc;
    border-radius: 7px;
    font-size: 15px;
    margin-bottom: 10px;
}

button {
    background: #16845e;
    color: white;
    border: none;
    padding: 12px 20px;
    border-radius: 7px;
    cursor: pointer;
    font-size: 15px;
}

button:hover {
    background: #106c4b;
}

.feedback {
    border-left: 5px solid #16845e;
}

.feedback p {
    font-weight: bold;
}

.table-container {
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 15px;
}

th,
td {
    padding: 13px;
    text-align: left;
    border-bottom: 1px solid #ddd;
}

th {
    background: #123b32;
    color: white;
}

.delete-button {
    background: #c0392b;
    padding: 8px 12px;
}

.delete-button:hover {
    background: #922b21;
}

.clear-button {
    background: #c0392b;
    margin-bottom: 25px;
}

.clear-button:hover {
    background: #922b21;
}

footer {
    background: #123b32;
    color: white;
    text-align: center;
    padding: 20px;
}

@media (max-width: 700px) {
    .summary {
        grid-template-columns: 1fr;
    }

    .header h1 {
        font-size: 28px;
    }

    .container {
        padding: 12px;
    }

    .welcome,
    .budget-section,
    .feedback,
    .expense-section,
    .records {
        padding: 18px;
    }
}
```

---

# FILE 3: script.js

```javascript
// ========================================
// SPENDWISE - INTERACTIVE BUDGET TRACKER
// ========================================


// 1. APPLICATION DATA

let monthlyBudget = 0;

// Array to store multiple expense records
let expenses = [];


// 2. SELECT HTML ELEMENTS

const budgetForm = document.getElementById("budgetForm");
const expenseForm = document.getElementById("expenseForm");

const budgetInput = document.getElementById("budgetInput");
const expenseName = document.getElementById("expenseName");
const expenseCategory = document.getElementById("expenseCategory");
const expenseAmount = document.getElementById("expenseAmount");

const totalBudgetDisplay = document.getElementById("totalBudget");
const totalExpensesDisplay = document.getElementById("totalExpenses");
const remainingBalanceDisplay = document.getElementById("remainingBalance");

const budgetStatus = document.getElementById("budgetStatus");
const expenseList = document.getElementById("expenseList");

const clearButton = document.getElementById("clearButton");


// 3. FORMAT CURRENCY

function formatCurrency(amount) {
    return "KSh " + amount.toLocaleString("en-KE", {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2
    });
}


// 4. CALCULATE TOTAL EXPENSES

function calculateTotalExpenses() {
    let total = 0;

    for (let expense of expenses) {
        total += expense.amount;
    }

    return total;
}


// 5. CALCULATE REMAINING BALANCE

function calculateRemainingBalance() {
    return monthlyBudget - calculateTotalExpenses();
}


// 6. UPDATE DASHBOARD

function updateDashboard() {

    const totalExpenses = calculateTotalExpenses();
    const remainingBalance = calculateRemainingBalance();

    // Update dashboard values
    totalBudgetDisplay.textContent = formatCurrency(monthlyBudget);

    totalExpensesDisplay.textContent =
        formatCurrency(totalExpenses);

    remainingBalanceDisplay.textContent =
        formatCurrency(remainingBalance);


    // Conditional budgeting feedback
    if (monthlyBudget === 0) {

        budgetStatus.textContent =
            "Please set your monthly budget first.";

    } else if (remainingBalance < 0) {

        budgetStatus.textContent =
            "Warning! You have exceeded your budget.";

    } else if (remainingBalance === 0) {

        budgetStatus.textContent =
            "You have used your entire budget.";

    } else if (totalExpenses >= monthlyBudget * 0.8) {

        budgetStatus.textContent =
            "Warning! You have used 80% or more of your budget.";

    } else {

        budgetStatus.textContent =
            "You are within your budget. Keep spending wisely!";

    }

    // Refresh expense records
    displayExpenses();
}


// 7. DISPLAY EXPENSES ON THE WEBPAGE

function displayExpenses() {

    expenseList.innerHTML = "";

    if (expenses.length === 0) {

        expenseList.innerHTML =
            '<tr><td colspan="4">No expenses recorded yet.</td></tr>';

        return;
    }

    // Loop through every expense record
    expenses.forEach(function(expense) {

        const row = document.createElement("tr");

        const nameCell = document.createElement("td");
        nameCell.textContent = expense.name;

        const categoryCell = document.createElement("td");
        categoryCell.textContent = expense.category;

        const amountCell = document.createElement("td");
        amountCell.textContent = formatCurrency(expense.amount);

        const actionCell = document.createElement("td");

        const deleteButton = document.createElement("button");
        deleteButton.textContent = "Delete";
        deleteButton.className = "delete-button";

        // Delete an individual expense
        deleteButton.addEventListener("click", function() {

            expenses = expenses.filter(function(item) {
                return item.id !== expense.id;
            });

            updateDashboard();

        });

        actionCell.appendChild(deleteButton);

        row.appendChild(nameCell);
        row.appendChild(categoryCell);
        row.appendChild(amountCell);
        row.appendChild(actionCell);

        expenseList.appendChild(row);

    });
}


// 8. HANDLE MONTHLY BUDGET FORM

budgetForm.addEventListener("submit", function(event) {

    event.preventDefault();

    const budget = Number(budgetInput.value);

    if (!Number.isFinite(budget) || budget <= 0) {

        alert("Please enter a valid budget greater than zero.");
        return;

    }

    monthlyBudget = budget;

    updateDashboard();

    alert("Your monthly budget has been updated successfully!");

    budgetForm.reset();

});


// 9. HANDLE ADDING EXPENSES

expenseForm.addEventListener("submit", function(event) {

    event.preventDefault();

    const name = expenseName.value.trim();
    const category = expenseCategory.value;
    const amount = Number(expenseAmount.value);

    // Validate user input
    if (name === "" || category === "") {

        alert("Please fill in all expense details.");
        return;

    }

    if (!Number.isFinite(amount) || amount <= 0) {

        alert("Please enter a valid expense amount.");
        return;

    }

    // Create an expense record
    const newExpense = {

        id: Date.now() + Math.random(),
        name: name,
        category: category,
        amount: amount

    };

    // Store the record in the array
    expenses.push(newExpense);

    // Update the dashboard
    updateDashboard();

    // Clear form fields
    expenseForm.reset();

});


// 10. CLEAR ALL EXPENSES

clearButton.addEventListener("click", function() {

    if (expenses.length === 0) {

        alert("There are no expenses to clear.");
        return;

    }

    const confirmClear = confirm(
        "Are you sure you want to delete all expenses?"
    );

    if (confirmClear) {

        expenses = [];

        updateDashboard();

        alert("All expenses have been cleared.");

    }

});


// 11. INITIAL DASHBOARD DISPLAY

updateDashboard();

console.log("SpendWise Interactive Budget Tracker loaded successfully.");
```

---

# FILE 4: README.md

# SpendWise — Interactive Budget Tracker

## Project Description

SpendWise is a personal budgeting application that helps users manage their monthly budgets and track their expenses.

This version improves the original SpendWise project by introducing JavaScript interactivity. Users can set a monthly budget, add expenses, view expense records, delete individual records and monitor their remaining balance directly on the webpage.

## Improvements Made This Week

- Added a monthly budget input form.
- Added an expense recording form.
- Added expense categories.
- Added automatic total expense calculations.
- Added automatic remaining balance calculations.
- Added budget status messages.
- Added the ability to delete individual expenses.
- Added a button to clear all expenses.
- Updated dashboard information dynamically.

## JavaScript Concepts Implemented

### 1. Conditional Statements

Conditional statements help SpendWise make decisions based on the user's financial information.

Examples include:

- Checking whether the monthly budget is valid.
- Checking whether an expense amount is valid.
- Warning users when they exceed their budget.
- Informing users when they have used 80% or more of their budget.

### 2. Arrays

An array named `expenses` stores multiple expense records.

Each record contains:

- Expense name.
- Expense category.
- Expense amount.
- Unique record ID.

The `push()` method adds new expenses, while `filter()` removes selected records.

### 3. Loops

The `for...of` loop calculates total expenses by processing each record in the array.

The `forEach()` method displays all expense records on the webpage.

### 4. DOM Manipulation

DOM manipulation allows JavaScript to update webpage content without reloading the page.

SpendWise uses:

- `getElementById()` to select HTML elements.
- `textContent` to update dashboard values.
- `createElement()` to create expense records.
- `appendChild()` to add records to the webpage.
- `innerHTML` to clear and refresh the expense table.

### 5. Event Handling

Event listeners allow the application to respond to user actions.

Examples include:

- Submitting the monthly budget form.
- Adding a new expense.
- Deleting an individual expense.
- Clearing all expenses.

The `preventDefault()` method prevents forms from automatically refreshing the webpage.

## Challenges and Solutions

**Challenge 1: Calculating expenses from multiple records**

Solution: An array was used to store expense records, and loops were used to calculate the total.

**Challenge 2: Updating dashboard information**

Solution: DOM manipulation was used to refresh the budget, total expenses and remaining balance whenever the data changes.

**Challenge 3: Handling invalid user input**

Solution: Conditional statements were used to validate budget and expense amounts before processing them.

**Challenge 4: Removing individual expenses**

Solution: The JavaScript `filter()` method was used to remove the selected expense while keeping the remaining records.

## How to Run the Project

1. Download or clone the GitHub repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` in a web browser.
4. Enter a monthly budget.
5. Add expenses using the expense form.
6. View the updated dashboard and expense records.
7. Try deleting individual expenses and clearing all records.

## Project Structure

```text
spendwise-budget-tracker/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

## Conclusion

SpendWise demonstrates how JavaScript can make a webpage interactive by collecting user input, storing multiple records, processing information and updating the DOM.

The project provides a foundation for developing more advanced budgeting features in future versions.

**Developer:** Mahamud Abdi
