# Professional Bookkeeper Accounting System

## Project Overview

A production-grade, double-entry bookkeeping system built with React.js, Node.js, Prisma ORM, and MySQL. Designed following accounting principles from Tally, Zoho Books, SAP, and Odoo.

---

## Table of Contents

1. [Vision & Goals](#vision--goals)
2. [Core Accounting Principles](#core-accounting-principles)
3. [Key Features](#key-features)
4. [Technology Stack](#technology-stack)
5. [System Modules](#system-modules)
6. [User Roles](#user-roles)
7. [Accounting Rules Summary](#accounting-rules-summary)

---

## Vision & Goals

### Vision
Build a professional-grade accounting software that handles complete bookkeeping operations with strict double-entry accounting, automated ledger management, and comprehensive financial reporting.

### Primary Goals

| Goal | Description |
|------|-------------|
| **Single Source of Truth** | Ledger is the ONLY source for all balances - no scattered balance fields |
| **Double-Entry Compliance** | Every transaction: Debit = Credit (always balanced) |
| **Automation** | Auto-create ledgers for Customers/Vendors, auto-post journal entries |
| **Immutability** | Journal entries cannot be deleted - only reversed |
| **Scalability** | Multi-company, multi-user, multi-currency support |
| **Real-time Reporting** | All reports derived from journal_lines in real-time |

---

## Core Accounting Principles

### The Golden Rules of Accounting (Implemented)

```
┌─────────────────────────────────────────────────────────────────┐
│                    DOUBLE-ENTRY SYSTEM                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   For every DEBIT, there must be an equal CREDIT                │
│                                                                 │
│   ┌─────────────────┐         ┌─────────────────┐              │
│   │     DEBIT       │    =    │     CREDIT      │              │
│   │   (Left Side)   │         │   (Right Side)  │              │
│   └─────────────────┘         └─────────────────┘              │
│                                                                 │
│   Assets ↑          = Debit   │   Assets ↓        = Credit     │
│   Expenses ↑        = Debit   │   Expenses ↓      = Credit     │
│   Liabilities ↓     = Debit   │   Liabilities ↑   = Credit     │
│   Equity ↓          = Debit   │   Equity ↑        = Credit     │
│   Income ↓          = Debit   │   Income ↑        = Credit     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Ledger as Single Source of Truth

```
┌─────────────────────────────────────────────────────────────────┐
│                  BALANCE CALCULATION FLOW                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Customer Balance = Opening Balance                            │
│                    + SUM(Debit from journal_lines)              │
│                    - SUM(Credit from journal_lines)             │
│                                                                 │
│   ❌ NEVER store balance in customer table                      │
│   ❌ NEVER store paid_amount in invoice table                   │
│   ❌ NEVER store balance_due anywhere                           │
│                                                                 │
│   ✅ ALWAYS calculate from journal_lines                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Key Features

### 1. Chart of Accounts (COA)
- Hierarchical account structure (Parent-Child)
- 5 Account Types: Assets, Liabilities, Equity, Income, Expenses
- Control Accounts for AR/AP
- Affects Balance Sheet / P&L flags

### 2. Unified Ledger System
- One ledger per entity (Customer, Vendor, Bank, Cash, Income, Expense)
- Auto-creation on Customer/Vendor creation
- Opening balance with Dr/Cr type
- All balances derived from journal entries

### 3. Customer Management
- Auto-ledger creation under Accounts Receivable
- Credit limit & credit period
- GST/Tax details
- Cannot delete if ledger has entries (soft delete only)

### 4. Vendor Management
- Auto-ledger creation under Accounts Payable
- Payment terms
- Tax details
- Cannot delete if ledger has entries (soft delete only)

### 5. Voucher System

| Voucher Type | Debit | Credit | Purpose |
|--------------|-------|--------|---------|
| Sales Invoice | Customer | Sales Income | Record sale |
| Sales Return | Sales Return | Customer | Record return from customer |
| Purchase Invoice | Purchase Expense | Vendor | Record purchase |
| Purchase Return | Vendor | Purchase Return | Record return to vendor |
| Receipt | Cash/Bank | Customer | Record customer payment |
| Payment | Vendor | Cash/Bank | Record payment to vendor |
| Contra | Cash/Bank | Cash/Bank | Transfer between accounts |
| Journal | Flexible | Flexible | Adjustments, depreciation |
| Debit Note | Vendor | Purchase Return | Reduce vendor liability |
| Credit Note | Sales Return | Customer | Reduce customer receivable |

### 6. Order Management (Non-Accounting)
- Sales Orders - Commitment tracking only
- Purchase Orders - Commitment tracking only
- NO journal entries from orders
- Accounting starts at Invoice stage

### 7. Inventory Management
- Multiple warehouses
- Stock adjustments
- Stock transfers
- Real-time stock tracking

### 8. Financial Reports
- Trial Balance
- Profit & Loss Statement
- Balance Sheet
- Ledger Reports
- Customer Outstanding
- Vendor Outstanding
- Aging Analysis
- Cash & Bank Summary

---

## Technology Stack

### Backend
```
┌─────────────────────────────────────────────────────────────────┐
│                      BACKEND STACK                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Runtime:        Node.js 18+                                   │
│   Framework:      Express.js                                    │
│   ORM:            Prisma                                        │
│   Database:       MySQL 8.0+                                    │
│   Authentication: JWT + bcrypt                                  │
│   Validation:     Zod / Joi                                     │
│   API Style:      RESTful                                       │
│   File Upload:    Multer + AWS S3 (optional)                    │
│   PDF Generation: PDFKit / Puppeteer                            │
│   Excel Export:   ExcelJS                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Frontend
```
┌─────────────────────────────────────────────────────────────────┐
│                      FRONTEND STACK                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Framework:      React.js 18+                                  │
│   Build Tool:     Vite                                          │
│   State:          Zustand / Redux Toolkit                       │
│   Routing:        React Router v6                               │
│   UI Library:     Tailwind CSS + Shadcn/ui                      │
│   Forms:          React Hook Form + Zod                         │
│   Tables:         TanStack Table                                │
│   Charts:         Recharts                                      │
│   HTTP Client:    Axios / TanStack Query                        │
│   Date Handling:  Day.js                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### DevOps & Tools
```
┌─────────────────────────────────────────────────────────────────┐
│                      DEVOPS & TOOLS                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Version Control:  Git + GitHub                                │
│   CI/CD:            GitHub Actions                              │
│   Containerization: Docker + Docker Compose                     │
│   Testing:          Jest + React Testing Library                │
│   API Testing:      Supertest                                   │
│   Linting:          ESLint + Prettier                           │
│   Documentation:    Swagger/OpenAPI                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## System Modules

### Module Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                     SYSTEM MODULES                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│   │   MASTERS   │  │   VOUCHERS  │  │   REPORTS   │            │
│   ├─────────────┤  ├─────────────┤  ├─────────────┤            │
│   │ • Companies │  │ • Sales Inv │  │ • Trial Bal │            │
│   │ • Users     │  │ • Purch Inv │  │ • P&L       │            │
│   │ • COA       │  │ • Receipt   │  │ • Balance   │            │
│   │ • Ledgers   │  │ • Payment   │  │ • Ledger    │            │
│   │ • Customers │  │ • Contra    │  │ • Aging     │            │
│   │ • Vendors   │  │ • Journal   │  │ • Cash/Bank │            │
│   │ • Products  │  │ • Returns   │  │ • Outstand. │            │
│   │ • Warehouses│  │ • Debit/Cr  │  │ • Day Book  │            │
│   └─────────────┘  └─────────────┘  └─────────────┘            │
│                                                                 │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│   │  INVENTORY  │  │   ORDERS    │  │   SETTINGS  │            │
│   ├─────────────┤  ├─────────────┤  ├─────────────┤            │
│   │ • Stock Adj │  │ • Sales Ord │  │ • Fiscal Yr │            │
│   │ • Transfers │  │ • Purch Ord │  │ • Sequences │            │
│   │ • Movement  │  │ • Quotations│  │ • Taxes     │            │
│   │ • Valuation │  │ • Tracking  │  │ • Roles     │            │
│   └─────────────┘  └─────────────┘  └─────────────┘            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## User Roles

| Role | Permissions |
|------|-------------|
| **SUPERADMIN** | Full system access, manage all companies |
| **ADMIN** | Company admin, manage users, all modules |
| **ACCOUNTANT** | Full accounting access, create/post vouchers |
| **USER** | Limited access, create drafts, view reports |
| **VIEWER** | Read-only access to assigned reports |

---

## Accounting Rules Summary

### Voucher → Journal Entry Mapping

```
┌─────────────────────────────────────────────────────────────────┐
│              VOUCHER TO JOURNAL ENTRY MAPPING                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SALES INVOICE (₹10,000 + 18% GST = ₹11,800)                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Dr  Customer Ledger              ₹11,800                │   │
│  │ Cr  Sales Income                          ₹10,000       │   │
│  │ Cr  GST Output                             ₹1,800       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  PURCHASE INVOICE (₹5,000 + 18% GST = ₹5,900)                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Dr  Purchase Expense             ₹5,000                 │   │
│  │ Dr  GST Input                      ₹900                 │   │
│  │ Cr  Vendor Ledger                          ₹5,900       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  RECEIPT VOUCHER (₹11,800 from Customer)                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Dr  Bank/Cash Ledger            ₹11,800                 │   │
│  │ Cr  Customer Ledger                       ₹11,800       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  PAYMENT VOUCHER (₹5,900 to Vendor)                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Dr  Vendor Ledger               ₹5,900                  │   │
│  │ Cr  Bank/Cash Ledger                       ₹5,900       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  CONTRA VOUCHER (Cash to Bank Transfer ₹50,000)                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Dr  Bank Ledger                 ₹50,000                 │   │
│  │ Cr  Cash Ledger                           ₹50,000       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Balance Calculation Queries

```sql
-- Customer Outstanding
SELECT
  c.customer_name,
  l.opening_balance,
  SUM(jl.debit_amount) as total_debit,
  SUM(jl.credit_amount) as total_credit,
  l.opening_balance + SUM(jl.debit_amount) - SUM(jl.credit_amount) as balance
FROM customers c
JOIN ledgers l ON c.ledger_id = l.id
LEFT JOIN journal_lines jl ON jl.ledger_id = l.id
LEFT JOIN journal_entries je ON jl.journal_entry_id = je.id
  AND je.status = 'Posted'
GROUP BY c.id;

-- Trial Balance
SELECT
  l.ledger_name,
  l.ledger_type,
  CASE WHEN closing_balance > 0 THEN closing_balance ELSE 0 END as debit,
  CASE WHEN closing_balance < 0 THEN ABS(closing_balance) ELSE 0 END as credit
FROM (
  SELECT
    l.*,
    l.opening_balance + COALESCE(SUM(jl.debit_amount), 0)
      - COALESCE(SUM(jl.credit_amount), 0) as closing_balance
  FROM ledgers l
  LEFT JOIN journal_lines jl ON jl.ledger_id = l.id
  GROUP BY l.id
) l;
```

---

## Project Directory Structure

```
accounting-system/
├── docs/
│   ├── PROJECT_OVERVIEW.md      # This file
│   ├── ARCHITECTURE.md          # System architecture
│   ├── API_CONTRACT.md          # API documentation
│   └── TASK_MASTER.md           # Implementation tasks
│
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma        # Database schema
│   │   ├── seed.ts              # Seed data (COA, etc.)
│   │   └── migrations/          # Database migrations
│   ├── src/
│   │   ├── config/              # Configuration files
│   │   ├── middleware/          # Express middleware
│   │   ├── modules/             # Feature modules
│   │   │   ├── auth/
│   │   │   ├── company/
│   │   │   ├── coa/
│   │   │   ├── ledger/
│   │   │   ├── customer/
│   │   │   ├── vendor/
│   │   │   ├── voucher/
│   │   │   ├── journal/
│   │   │   ├── invoice/
│   │   │   ├── payment/
│   │   │   ├── inventory/
│   │   │   └── reports/
│   │   ├── services/            # Shared services
│   │   │   ├── journal.service.ts
│   │   │   ├── ledger.service.ts
│   │   │   └── sequence.service.ts
│   │   ├── utils/               # Utility functions
│   │   └── app.ts               # Express app
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/
│   ├── src/
│   │   ├── components/          # Reusable components
│   │   ├── pages/               # Page components
│   │   ├── hooks/               # Custom hooks
│   │   ├── services/            # API services
│   │   ├── store/               # State management
│   │   ├── utils/               # Utility functions
│   │   └── App.tsx
│   ├── package.json
│   └── vite.config.ts
│
├── docker-compose.yml
└── README.md
```

---

## Quick Start Guide

### Prerequisites
- Node.js 18+
- MySQL 8.0+
- npm or yarn

### Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your database credentials
npx prisma generate
npx prisma migrate dev
npx prisma db seed
npm run dev
```

### Frontend Setup
```bash
cd frontend
npm install
cp .env.example .env
# Edit .env with your API URL
npm run dev
```

---

## Success Metrics

| Metric | Target |
|--------|--------|
| Trial Balance Error Rate | 0% (Debit = Credit always) |
| Ledger Sync Issues | 0 (Single source of truth) |
| Report Generation Time | < 2 seconds |
| API Response Time | < 200ms average |
| Concurrent Users | 100+ per company |

---

## Next Steps

1. Review **ARCHITECTURE.md** for detailed system design
2. Review **API_CONTRACT.md** for all API endpoints
3. Follow **TASK_MASTER.md** for step-by-step implementation

---

*This document serves as the foundation for building a production-grade accounting system.*
