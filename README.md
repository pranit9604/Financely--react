<p align="center">
  <img src="docs/banner.png" alt="Financely – personal finance tracker with charts and CSV import/export" width="100%" />
</p>

<h1 align="center">💰 Financely</h1>

<p align="center">
  A personal finance tracker built with <b>React</b> and <b>Firebase</b>. Log income and expenses, see where your money goes with charts, and move your data in and out with CSV files.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Firebase-Auth_%2B_Firestore-FFCA28?logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Ant_Design-5-0170FE?logo=antdesign&logoColor=white" alt="Ant Design" />
</p>

---

## ✨ Features

- 🔐 **Authentication** – sign up / log in with email and password, or continue with **Google**
- 📊 **Dashboard cards** – current balance, total income and total expenses (in ₹)
- ➕ **Add income and expenses** through modal forms with name, amount, date and tag
- 📈 **Analytics** – a **line chart** of transactions over time and a **pie chart** of spending by tag
- 🔎 **Transactions table** – search by name, filter by income/expense, sort by date or amount
- 📤 **Export to CSV** – download all transactions as `transactions.csv`
- 📥 **Import from CSV** – bulk-add transactions from a file
- ☁️ **Cloud storage** – every user's transactions are saved in Firestore under `users/{uid}/transactions`
- 🔔 **Toast notifications** for success and error messages

## 🛠️ Tech Stack

| Area          | Technology |
| ------------- | ---------- |
| Framework     | React 18 (Create React App), React Router 6 |
| UI            | Ant Design 5, custom CSS |
| Charts        | `@ant-design/charts` (Line, Pie) |
| Auth & DB     | Firebase Authentication, Cloud Firestore, `react-firebase-hooks` |
| CSV           | PapaParse |
| Utilities     | Moment.js, React Toastify |

## 📂 Project Structure

```
Financely--react/
└── src/
    ├── App.js                    # Routes: "/" (sign up / sign in) and "/dashboard"
    ├── firebase.js               # Firebase app, auth, Firestore, Google provider
    ├── pages/
    │   ├── Signup.js
    │   └── Dashboard.js          # Loads / adds transactions, totals
    └── components/
        ├── Header/
        ├── signupsignin/         # Email + Google auth forms
        ├── Cards/                # Balance, income, expense cards
        ├── Modal/                # addIncome.js, addExpense.js
        ├── Charts/               # Line + pie charts
        ├── TransactionsTable/    # Search, filter, sort, CSV import/export
        ├── NoTransactions.js
        ├── Input/
        └── Button/
```

## 🚀 Getting Started

**Prerequisites:** Node.js 18+ and npm.

```bash
# 1. Clone the repository
git clone https://github.com/pranit9604/Financely--react.git
cd Financely--react

# 2. Install dependencies
npm install

# 3. Start the app
npm start
```

Open **http://localhost:3000** in your browser.

### Using your own Firebase project (optional)

1. Create a project in the [Firebase console](https://console.firebase.google.com/).
2. Enable **Authentication → Email/Password** and **Google** sign-in.
3. Create a **Cloud Firestore** database.
4. Replace the `firebaseConfig` object in `src/firebase.js` with your project's config.

### CSV format for import

Use the same columns as the exported file (a header row is required):

```csv
name,type,tag,date,amount
Salary,income,salary,2024-06-01,50000
Groceries,expense,food,2024-06-03,1800
```

### Available scripts

| Command         | What it does                     |
| --------------- | -------------------------------- |
| `npm start`     | Run the app in development mode  |
| `npm test`      | Run tests in watch mode          |
| `npm run build` | Build the app for production     |

## 🗺️ Roadmap

- [ ] Make the **Reset Balance** button clear all transactions
- [ ] Edit and delete individual transactions
- [ ] Monthly budgets and alerts

## 👤 Author

**Pranit Kakan** – [@pranit9604](https://github.com/pranit9604)

If you like this project, please give it a ⭐!
