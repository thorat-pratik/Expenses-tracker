# Expense Tracker

A responsive expense management web application built with React. Users can add income and expense transactions, view their current balance, track totals, review transaction history, and remove entries.

**Live Demo:** Add your deployed link here  
**Repository:** https://github.com/thorat-pratik/Expenses-tracker

![Expense Tracker Preview](./screenshots/expense-tracker.png)

> Add a screenshot at `screenshots/expense-tracker.png` to display it here.

## Features

- View the current account balance
- Track total income and expenses
- Add labeled transactions
- Use positive amounts for income and negative amounts for expenses
- Display transactions in a chronological history
- Remove unwanted transactions
- Indian Rupee (`₹`) formatting
- Responsive and lightweight interface
- Global state management using React Context

## Technologies Used

- React 17
- React Hooks
- React Context API
- `useReducer`
- JavaScript
- CSS3
- HTML5
- Create React App
- Material UI
- Axios
- Firebase
- React Router

> The dependencies may include additional libraries, but the core expense tracking functionality is implemented with React components, Context API, and a reducer.

## How It Works

The application calculates values from the transaction list:

- **Balance:** Sum of all positive and negative transaction amounts
- **Income:** Sum of all positive amounts
- **Expenses:** Absolute sum of all negative amounts
- **History:** Displays every transaction and supports deletion
- **Transaction ID:** Generated randomly when a transaction is added

State is managed through `GlobalState.js` and updated using `AppReducer.js`.

```text
src
├── components
│   ├── AddTransaction.js
│   ├── Balance.js
│   ├── Header.js
│   ├── IncomeExpenses.js
│   ├── Transaction.js
│   └── TransactionList.js
├── context
│   ├── AppReducer.js
│   └── GlobalState.js
├── App.css
├── App.js
└── index.js
```

## Getting Started

### Prerequisites

Make sure you have Node.js and npm installed.

- Node.js: https://nodejs.org/
- npm: Included with Node.js

### Installation

1. Clone the repository:

```bash
git clone https://github.com/thorat-pratik/Expenses-tracker.git
```

2. Navigate to the project directory:

```bash
cd Expenses-tracker
```

3. Install dependencies:

```bash
npm install
```

4. Start the development server:

```bash
npm start
```

5. Open http://localhost:3000 in your browser.

## Available Scripts

### `npm start`

Runs the app in development mode.

### `npm test`

Runs the test suite in watch mode.

### `npm run build`

Creates an optimized production build in the `build` directory.

### `npm run eject`

Exposes Create React App configuration files. This is a one-way operation.

## Usage

1. Enter a descriptive label, such as **Salary** or **Groceries**.
2. Enter an amount:
   - Use a positive value for income, such as `50000`
   - Use a negative value for an expense, such as `-2500`
3. Select **Add transaction**.
4. The balance, income, expense, and history sections update automatically.
5. Move the pointer over a transaction to reveal the delete button.

## Project Highlights

- Demonstrates component-based React development
- Uses React Context to share application state
- Uses `useReducer` for predictable state updates
- Separates reusable UI components from global state logic
- Formats financial values for Indian currency conventions
- Uses conditional classes to distinguish income and expenses
- Provides a clean, centered interface with responsive styling

## Possible Improvements

- Persist transactions in Firebase, local storage, or a database
- Add authentication and user accounts
- Add categories and category filters
- Add monthly and yearly reports
- Add charts and visual analytics
- Improve form validation
- Allow editing existing transactions
- Add search and sorting
- Add unit and integration tests
- Improve accessibility and mobile layouts
- Export transaction data as CSV or PDF

## Data Storage

Transactions are currently maintained in the application's in-memory React state. Therefore, they reset when the page is refreshed or the application restarts.

## Author

**Pratik Thorat**

- GitHub: https://github.com/thorat-pratik

## License

No license is currently specified. Add an appropriate open-source license if you plan to distribute the project publicly.

---

This project was created as a React expense tracking application and demonstrates state management, reusable components, financial calculations, and responsive UI development.
