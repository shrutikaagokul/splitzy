# Splitzy – Smart Expense Splitter

Splitzy is a web-based group expense management application that helps users record shared expenses, divide costs among group members, track individual balances, and manage settlements.

It simplifies the process of handling group expenses by providing a clear view of who paid, who owes, and how much needs to be settled.

## Features

- **Group Management:** Create and manage groups for shared expenses.
- **Expense Tracking:** Add expenses and maintain an expense history.
- **Expense Splitting:** Divide expenses among group members.
- **Balance Summary:** View individual balances and outstanding amounts.
- **Settlement Tracking:** Check pending settlements and track payments.
- **Local Data Storage:** Save application data using browser LocalStorage.

## Tech Stack

- React.js
- JavaScript
- HTML5
- CSS3
- Vite
- Browser LocalStorage

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory:

   ```bash
   cd splitzy
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL displayed in your terminal.

## Project Structure

```text
splitzy/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── App.jsx
│   ├── main.jsx
│   └── ...
├── index.html
├── package.json
└── vite.config.js
```

*The structure may vary depending on the final project implementation.*

## Data Storage

Splitzy uses browser LocalStorage to retain expense and group information locally. No separate backend or database is required.

## Project Information

**Project Name:** Splitzy – Smart Expense Splitter  
**Domain:** Web Development  
**Developed as:** Web Programming Model Lab Project

## Future Enhancements

- User authentication and individual accounts
- Cloud-based data storage
- Expense analytics and visual reports
- Multi-device synchronisation

---

**Splitzy makes managing shared expenses simpler, clearer, and more organised.**
