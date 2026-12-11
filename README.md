# SpendWise — Advanced Personal Finance & Expense Management

<p align="center">
  **Track money. Understand spending. Plan ahead. Split fairly. Save smarter.**
</p>

<p align="center">
  <a href="https://spendwise-one-gamma.vercel.app/">Live Application</a> ·
  <a href="https://github.com/Parv161/spendwise">GitHub Repository</a> ·
  <a href="https://www.linkedin.com/in/parv-vats-04879b389/">Developer LinkedIn</a>
</p>

---

## 1. Overview

**SpendWise** is a full-stack personal finance management and expense-splitting platform designed to help individuals and groups manage their finances more effectively.

Built with Next.js 15 and TypeScript, it combines personal expense tracking, budget planning, financial analytics, shared expense management, savings goals, and receipt scanning in a unified application.

Unlike conventional expense trackers that focus primarily on recording transactions, SpendWise also provides tools for understanding financial behaviour, managing shared liabilities, and making informed financial decisions.

The platform is designed for students, young professionals, roommates, and groups who want better control over their finances.

## 2. Application Screenshots

### Financial Dashboard

The dashboard provides an overview of financial activity, including income, expenses, cash flow, budgets, and spending analytics.

![SpendWise Dashboard](docs/screenshots/dashboard.png)

### Transaction Management

Manage income and expenses with transaction categorization, filtering, sorting, and financial record management.

![SpendWise Transactions](docs/screenshots/transactions.png)

### Budget Planner

Plan monthly spending, configure category-specific budgets, and monitor budget utilization through visual indicators.

![SpendWise Budget Planner](docs/screenshots/budget.png)

### Group Expense Management

Manage shared expenses, calculate individual balances, and simplify settlements between group members.

![SpendWise Group Expenses](docs/screenshots/group-expenses.png)

---

## 3. Core Features

### Financial Dashboard
- Income, expenses, and net cash-flow overview.
- Interactive financial visualizations.
- Category-wise spending analysis.
- Budget utilization indicators.
- Savings milestone tracking.
- Contextual financial insights.

### Transaction Management
- Create, edit, and delete transactions.
- Categorize income and expenses.
- Search and filter financial records.
- Sort transactions by date and amount.
- CSV import and export.
- Duplicate transaction prevention during CSV imports.

### Budget Planning
- Monthly spending limits.
- Category-specific budgets.
- Customizable spending alert thresholds.
- Interactive 50/30/20 budgeting planner.
- Comparison of planned and actual expenditure.

### Group Expense Splitting
- Create and manage expense-sharing groups.
- Support for equal, exact, percentage, and weighted splits.
- Calculate individual participant balances.
- Track settlements between members.
- Greedy debt simplification algorithm.

### Savings Goals & Challenges
- Create savings goals with target amounts and dates.
- Track deposits and withdrawals.
- Calculate suggested monthly contributions.
- Monitor savings milestones.
- Participate in savings challenges.

### Cash Flow Calendar
- Calendar-based financial activity tracking.
- View upcoming financial commitments.
- Distinguish confirmed transactions from expected expenses.
- Visualize projected daily balances.

### Receipt Scanner
- Upload receipt images.
- Extract merchant, date, amount, and tax information.
- Suggest transaction categories.
- Review extracted information before creating transactions.

### Financial Health Overview
- Consolidated financial health score.
- Savings-rate analysis.
- Budget adherence evaluation.
- Emergency-fund readiness indicators.
- Spending stability analysis.

### AI Financial Assistant
- Ask questions about financial activity.
- Get contextual budget and spending insights.
- Receive explanations of financial trends.
- Access deterministic fallback responses when AI assistance is unavailable.

---

## 4. Technology Stack

| Layer | Technologies |
|---|---|
| Framework | Next.js 15 |
| Programming Language | TypeScript |
| UI Styling | Tailwind CSS 3.4 |
| Database | PostgreSQL / Supabase |
| Data Visualization | Recharts |
| Icons | Lucide React |
| Testing | Vitest |
| Deployment | Vercel |

---

## 5. Engineering & Algorithmic Highlights

### 5.1 Greedy Debt Simplification Algorithm

One of the core algorithmic components of SpendWise is its group debt settlement engine.

When multiple people share expenses, several outstanding debts can arise between participants. The settlement engine calculates net balances and generates a simplified set of direct transfers.

**Algorithm workflow:**

1. Calculate the net balance of every participant.
2. Separate participants into debtors and creditors.
3. Sort debtors and creditors according to their outstanding balances.
4. Match the largest outstanding debtor with the largest creditor.
5. Transfer the minimum of the two outstanding amounts.
6. Update balances and continue until all balances are settled.

**Complexity Analysis:**

- Sorting: O(N log N)
- Settlement processing: O(N)
- Overall time complexity: O(N log N)
- Auxiliary space: O(N)

The algorithm produces at most N - 1 settlement transactions while preserving the participants' net balances.

### 5.2 Financial Precision

Financial calculations use integer minor units (paise) instead of floating-point arithmetic.

This helps avoid common precision errors in monetary calculations.

For example:

```typescript
const paise = Math.round(rupees * 100);
```

Using integer-based monetary representation helps maintain accuracy in expense splitting, settlements, and budget calculations.

### 5.3 Data Integrity

SpendWise incorporates financial validation and consistency checks, including:

- Validation of percentage-based expense allocations.
- Verification of exact split totals.
- Deterministic distribution of remainder paise.
- Prevention of duplicate CSV imports.
- Preservation of net balances during debt settlements.

---

## 6. Getting Started

### Prerequisites

- Node.js 20 or later.
- npm 10 or later.
- Git.

### Clone the Repository

```bash
git clone https://github.com/Parv161/spendwise.git
cd spendwise
```

### Install Dependencies

```bash
npm install
```

### Environment Configuration

Create a local environment file:

```bash
cp .env.example .env.local
```

Configure the required environment variables if you want to connect your own Supabase project.

Never commit private credentials, service-role keys, or API secrets.

### Start the Development Server

```bash
npm run dev
```

Open your browser:

```text
http://localhost:3000
```

---

## 7. Database Configuration

SpendWise supports a Supabase-backed database configuration.

To configure your own database:

1. Create a project on [Supabase](https://supabase.com/).
2. Open the Supabase SQL Editor.
3. Execute the SQL statements in `database/schema.sql`.
4. Execute `database/seed.sql` to initialize the supported seed data.
5. Configure the following variables in `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

The application also provides a demonstration-data experience for exploring its functionality.

---

## 8. Testing

SpendWise uses Vitest for automated testing.

Run the test suite:

```bash
npm test
```

The documented test areas include:

- Currency and paise arithmetic.
- Expense splitting and allocation.
- Group balance calculations.
- Greedy debt settlement.
- Financial forecasting and simulation integrity.

---

## 9. Future Development

Potential areas for further development include:

- More advanced financial forecasting.
- Improved financial analytics.
- Expanded automated test coverage.
- Enhanced financial insights.
- Additional financial planning capabilities.
- Improved accessibility and user experience.

---

## 10. Live Application

**Explore SpendWise:**

https://spendwise-one-gamma.vercel.app/

The application includes fictional demonstration financial records for exploring its functionality.

---

## 11. Author

**Parv Vats**

B.Tech Computer Science Student | Software Development | Open Source Contributor in Progress

- GitHub: [@Parv161](https://github.com/Parv161)
- LinkedIn: [Parv Vats](https://www.linkedin.com/in/parv-vats-04879b389/)

---

<p align="center">
  **SpendWise — Making financial management smarter and simpler.**
</p>
