
// SpendWise Budget Tracker
// JavaScript Foundation - Week 6

// 1. Variables
let monthlyBudget = 0;
let expenses = [];

// 2. Collect monthly budget
monthlyBudget = Number(prompt("Enter your monthly budget (KSh):"));

// 3. Collect number of expenses
let expenseCount = Number(prompt("How many expenses do you have?"));

// 4. Collect expenses
for (let i = 0; i < expenseCount; i++) {
    let name = prompt("Enter expense name:");
    let amount = Number(prompt("Enter expense amount (KSh):"));

    expenses.push({
        name: name,
        amount: amount
    });
}

// 5. Calculate total expenses
function calculateTotal(expenses) {
    let total = 0;

    for (let expense of expenses) {
        total += expense.amount;
    }

    return total;
}

// 6. Calculate remaining balance
function calculateBalance(budget, total) {
    return budget - total;
}

// 7. Display results
let totalExpenses = calculateTotal(expenses);
let remainingBalance = calculateBalance(monthlyBudget, totalExpenses);

console.log("===== SPENDWISE REPORT =====");
console.log("Monthly Budget: KSh " + monthlyBudget);
console.log("Total Expenses: KSh " + totalExpenses);
console.log("Remaining Balance: KSh " + remainingBalance);
console.log("============================");
