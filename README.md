# SCMS: Samiti & Cooperative Management System

A web application for running a samiti or cooperative: members, savings, shares, loans, cash and bank, accounting, branches and reports in one place. Every money movement is posted to a double-entry ledger, and every balance is calculated from it.

![PHP](https://img.shields.io/badge/PHP-8.3+-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB%20%2F%20MySQL-003545?logo=mariadb&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)

## Features

| Area | What it covers |
|---|---|
| **Members** | Registration, member number per branch, nominees, private documents, CSV import, statements, admission fee |
| **Savings** | Savings schemes including DPS and FDR terms, deposits, withdrawals, interest, arrears report |
| **Shares** | Share capital and dividends |
| **Loans** | Applications with guarantors and collateral, approval, disbursement, repayment with penalties, rescheduling, write-off and recovery |
| **Cash & bank** | Cash drawers, bank accounts, transfers, bank reconciliation |
| **Accounting** | Chart of accounts, journal, income and expense vouchers, financial years and year-end closing |
| **Reports** | Cash book, ledger, trial balance, income & expenditure, balance sheet, loan portfolio, savings and branch reports, with CSV download |
| **SMS** | Optional messages to members for postings and installment reminders |

The interface has a Bangla translation ([lang/bn.json](lang/bn.json)).

## How it protects the accounts

- **The ledger is the source of truth.** Balances and reports are sums of posted journal lines. A weekly job reports any cached balance that differs from the ledger.
- **Posted entries are never edited.** Corrections are made with a reversing entry.
- **Maker-checker.** By default, the person who writes an income or expense voucher cannot post it. Large withdrawals can require approval.
- **Branch isolation.** Staff see only the branches they are assigned to.
- **Role-based access.** Ready-made roles: Field Officer, Cashier, Branch Manager, Accountant and Auditor.

## Architecture

| Part | Responsibility |
|---|---|
| This repository | Members, dashboard, roles, menu, first set-up |
| [`scms/finance`](https://github.com/rakibhosain2302/scms-finance) | Accounting engine, savings, shares, loans, cash and bank, reports |
| `nit/master` (private package) | Sign-in, users, roles and permissions, branches, approvals, activity log, UI layout |

The design decisions are described in [docs/architecture.md](docs/architecture.md).

## Installation

> [!NOTE]
> SCMS depends on `nit/master`, which is a private package. Without access to it, `composer install` will fail, so this repository is mainly for reading the code.

**Requirements:** PHP 8.3+ with `pdo_mysql`, Composer, and MariaDB 10.6+ or MySQL 8. SQLite is not supported for finance postings.

1. Clone this repository and get both packages. Then set their paths under `repositories` in `composer.json`.

2. Install and create the environment file:

   ```bash
   composer install
   cp .env.example .env
   php artisan key:generate
   ```

3. Set `DB_CONNECTION=mariadb` (or `mysql`) and the other `DB_*` values in `.env`, then run:

   ```bash
   php artisan migrate
   php artisan scms:setup --admin-email=you@example.com --branch="Head Office" --branch-code=HO
   php artisan storage:link
   php artisan serve
   ```

`scms:setup` creates the admin, roles, chart of accounts, first branch, financial year and cash drawer. It prints the admin password once and is safe to run again. Add `--samples` for sample savings schemes and loan products.

For production settings, the scheduler and moving existing data in, see [docs/deployment.md](docs/deployment.md).

## Tests

The tests need an empty MariaDB database named `scms_test` and refuse to run on any other:

```bash
php artisan test
```

## Not included yet

- Transactions between branches
- Statutory report format of the cooperative department
- Self-service portal for members

## Author

**Rakib Hosain** · [Portfolio](https://rakibhosain.vercel.app) · [GitHub](https://github.com/rakibhosain2302)
