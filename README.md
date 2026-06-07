# Expense-Tracker-
Every day, millions of people spend money on groceries, transportation, food, shopping, and countless other expenses. Yet many struggle to answer a simple question: “Where did my money go?”  To solve this problem, I created a Daily Expense Tracking Tool — a smart and easy-to-use solution that helps people record, monitor

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Expense Tracker</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <div class="container"> 

    <div class="header"> 
      <h1>💰 Expense Tracker</h1>
      <p class="month">May 2026</p>
    </div>

    <div class="summary-cards"> 
      <div class="card">       
        <p>Total Spent</p>      
        <h2 id="total-amount">Rs. 0</h2> 
      </div>                            
      <div class="card">                
        <p>Total Entries</p>
        <h2 id="total-count">0</h2>
      </div>
    </div>

    <div class="form-box">  
      <h3>Add New Expense</h3>
      <div class="form-row"> 
        <input type="text" id="expense-name" placeholder="Expense name (e.g. Lunch)" />
        <input type="number" id="expense-amount" placeholder="Amount (e.g. 500)" />
      </div>
      <div class="form-row">
        <select id="expense-category">
          <option value="Food">🍔 Food</option> 
          <option value="Transport">🚌 Transport</option>
          <option value="Shopping">🛍️ Shopping</option>
          <option value="Bills">💡 Bills</option>
          <option value="Other">📦 Other</option>
        </select>
        <button onclick="addExpense()">+ Add Expense</button> 
      </div>  
    </div>

    <div class="list-box"> 
      <h3>Recent Expenses</h3>
      <ul id="expense-list">
        <li class="empty-msg">No expenses yet. Add one above!</li>
      </ul>
    </div>

  </div>

  <script src="app.js"></script>
</body>
</html>


* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', sans-serif;
}

body {
  background: #f0f4ff;
  min-height: 100vh;
  padding: 30px 16px;
}

.container {
  max-width: 600px;
  margin: 0 auto;
}

.header {
  background: #4f46e5;
  border-radius: 16px;
  padding: 28px 24px;
  color: white;
  margin-bottom: 16px;
}

.header h1 {
  font-size: 26px;
  font-weight: 700;
}

.header .month {
  font-size: 13px;
  opacity: 0.75;
  margin-top: 4px;
}

.summary-cards {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-bottom: 16px;
}

.card {
  background: white;
  border-radius: 12px;
  padding: 16px 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}

.card p {
  font-size: 13px;
  color: #6b7280;
  margin-bottom: 6px;
}

.card h2 {
  font-size: 22px;
  font-weight: 700;
  color: #4f46e5;
}

.form-box {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
  margin-bottom: 16px;
}

.form-box h3 {
  font-size: 15px;
  font-weight: 600;
  color: #1e1b4b;
  margin-bottom: 14px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 10px;
}

input, select {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #e0e7ff;
  border-radius: 8px;
  font-size: 13px;
  background: #f8f9ff;
  color: #111827;
  outline: none;
}

input:focus, select:focus {
  border-color: #4f46e5;
}

button {
  width: 100%;
  padding: 10px;
  background: #4f46e5;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
}

button:hover {
  background: #4338ca;
}

.list-box {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}

.list-box h3 {
  font-size: 15px;
  font-weight: 600;
  color: #1e1b4b;
  margin-bottom: 14px;
}

ul {
  list-style: none;
}

.expense-item {
  display: flex;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid #f3f4f6;
}

.expense-item:last-child {
  border-bottom: none;
}

.icon-box {
  width: 38px;
  height: 38px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  margin-right: 12px;
  flex-shrink: 0;
}

.icon-Food       { background: #fef3c7; }
.icon-Transport  { background: #dbeafe; }
.icon-Shopping   { background: #fce7f3; }
.icon-Bills      { background: #d1fae5; }
.icon-Other      { background: #f3f4f6; }

.expense-info {
  flex: 1;
}

.expense-info .name {
  font-size: 14px;
  font-weight: 500;
  color: #111827;
}

.expense-info .meta {
  font-size: 11px;
  color: #9ca3af;
  margin-top: 2px;
}

.expense-amount {
  font-size: 14px;
  font-weight: 600;
  color: #dc2626;
  margin-right: 12px;
}

.delete-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 16px;
  width: auto;
  padding: 4px;
  color: #ef4444;
}

.empty-msg {
  text-align: center;
  color: #9ca3af;
  font-size: 13px;
  padding: 20px 0;
}




let expenses = JSON.parse(localStorage.getItem('expenses')) || [];

const icons = {
  Food: '🍔',
  Transport: '🚌',
  Shopping: '🛍️',
  Bills: '💡',
  Other: '📦'
};

function saveAndRender() {
  localStorage.setItem('expenses', JSON.stringify(expenses));
  renderList();
  updateSummary();
}

function addExpense() {
  const name     = document.getElementById('expense-name').value.trim();
  const amount   = parseFloat(document.getElementById('expense-amount').value);
  const category = document.getElementById('expense-category').value;

  if (!name || isNaN(amount) || amount <= 0) {
    alert('Please enter a valid name and amount!');
    return;
  }

  const expense = {
    id: Date.now(),
    name,
    amount,
    category,
    date: new Date().toLocaleDateString()
  };

  expenses.push(expense);
  saveAndRender();

  document.getElementById('expense-name').value   = '';
  document.getElementById('expense-amount').value = '';
}

function deleteExpense(id) {
  expenses = expenses.filter(e => e.id !== id);
  saveAndRender();
}

function renderList() {
  const list = document.getElementById('expense-list');

  if (expenses.length === 0) {
    list.innerHTML = '<li class="empty-msg">No expenses yet. Add one above!</li>';
    return;
  }

  list.innerHTML = [...expenses].reverse().map(e => `
    <li class="expense-item">
      <div class="icon-box icon-${e.category}">${icons[e.category]}</div>
      <div class="expense-info">
        <div class="name">${e.name}</div>
        <div class="meta">${e.category} • ${e.date}</div>
      </div>
      <div class="expense-amount">- Rs. ${e.amount.toLocaleString()}</div>
      <button class="delete-btn" onclick="deleteExpense(${e.id})">🗑️</button>
    </li>
  `).join('');
}

function updateSummary() {
  const total = expenses.reduce((sum, e) => sum + e.amount, 0);
  document.getElementById('total-amount').textContent = 'Rs. ' + total.toLocaleString();
  document.getElementById('total-count').textContent  = expenses.length;
}

renderList();
updateSummary();
