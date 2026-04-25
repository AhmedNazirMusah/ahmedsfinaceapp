# Project Mandates (GEMINI.md)

This document outlines the foundational engineering standards and architectural mandates for the Expense Tracker project.

## 1. Architectural Standards
- **Modularization:** The current monolithic `App.jsx` must be refactored into smaller, focused components. 
  - `Summary`: For displaying Income, Expenses, and Balance.
  - `TransactionForm`: For adding new transactions.
  - `TransactionList`: For displaying and filtering transactions.
  - `Filters`: For filtering transactions by type and category.
- **Component Structure:** Place components in `src/components/`. Each component should have its own file.

## 2. Data Integrity & Logic
- **Numeric Handling:** All transaction `amount` values must be stored and processed as **Numbers**, not strings. Ensure proper casting when receiving input from the UI.
- **Bug Fixes:** Prioritize fixing identified logic errors (e.g., Freelance Work marked as expense, string concatenation in totals).
- **Validation:** Transactions must have a valid description and a positive amount before being added.

## 3. Styling & UI
- **Consistency:** Maintain the existing aesthetic but improve layout spacing and responsiveness.
- **Visual Feedback:** Provide clear visual indicators for Income (green) vs. Expenses (red).

## 4. Development Workflow
- **Verification:** Always verify that totals (Income, Expenses, Balance) calculate correctly after any change to the transaction logic.
- **Refactoring:** Gradually move messy inline logic into helper functions or hooks (e.g., a custom `useTransactions` hook).
