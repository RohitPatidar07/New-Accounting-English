# System Architecture

## Professional Bookkeeper Accounting System - Technical Architecture

---

## Table of Contents

1. [High-Level Architecture](#high-level-architecture)
2. [Database Architecture](#database-architecture)
3. [Backend Architecture](#backend-architecture)
4. [Frontend Architecture](#frontend-architecture)
5. [Core Accounting Engine](#core-accounting-engine)
6. [Data Flow Diagrams](#data-flow-diagrams)
7. [Security Architecture](#security-architecture)
8. [Deployment Architecture](#deployment-architecture)

---

## High-Level Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           SYSTEM ARCHITECTURE                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                         CLIENT LAYER                                 │  │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                  │  │
│   │  │   Web App   │  │ Mobile App  │  │   Desktop   │                  │  │
│   │  │  (React.js) │  │  (Future)   │  │  (Future)   │                  │  │
│   │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                  │  │
│   └─────────┼────────────────┼────────────────┼─────────────────────────┘  │
│             │                │                │                             │
│             └────────────────┼────────────────┘                             │
│                              ▼                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                        API GATEWAY                                   │  │
│   │                    (Rate Limiting, Auth)                            │  │
│   └──────────────────────────┬──────────────────────────────────────────┘  │
│                              ▼                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                      APPLICATION LAYER                               │  │
│   │                       (Node.js/Express)                              │  │
│   │  ┌─────────────────────────────────────────────────────────────┐    │  │
│   │  │                    BUSINESS LOGIC                            │    │  │
│   │  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐            │    │  │
│   │  │  │ Masters │ │Vouchers │ │ Reports │ │Inventory│            │    │  │
│   │  │  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘            │    │  │
│   │  └───────┼───────────┼───────────┼───────────┼──────────────────┘    │  │
│   │          └───────────┼───────────┼───────────┘                       │  │
│   │                      ▼           ▼                                   │  │
│   │          ┌───────────────────────────────────┐                       │  │
│   │          │    ACCOUNTING ENGINE (CORE)       │                       │  │
│   │          │  • Journal Entry Creation         │                       │  │
│   │          │  • Ledger Balance Calculation     │                       │  │
│   │          │  • Double-Entry Validation        │                       │  │
│   │          └───────────────┬───────────────────┘                       │  │
│   └──────────────────────────┼──────────────────────────────────────────┘  │
│                              ▼                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                        DATA LAYER                                    │  │
│   │                      (Prisma ORM)                                    │  │
│   └──────────────────────────┬──────────────────────────────────────────┘  │
│                              ▼                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                     DATABASE LAYER                                   │  │
│   │                       (MySQL 8.0)                                    │  │
│   │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │  │
│   │  │companies│ │ ledgers │ │journal_ │ │customers│ │vouchers │       │  │
│   │  │         │ │         │ │ entries │ │         │ │         │       │  │
│   │  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘       │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Database Architecture

### Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        DATABASE ENTITY RELATIONSHIPS                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────┐                                                            │
│  │  COMPANIES  │◄────────────────────────────────────────┐                  │
│  └──────┬──────┘                                         │                  │
│         │                                                │                  │
│         │ 1:N                                            │                  │
│         ▼                                                │                  │
│  ┌─────────────┐      ┌─────────────────┐               │                  │
│  │    USERS    │      │  FISCAL_YEARS   │               │                  │
│  └─────────────┘      └─────────────────┘               │                  │
│                                                          │                  │
│         ┌────────────────────────────────────────────────┘                  │
│         │                                                                   │
│         ▼                                                                   │
│  ┌─────────────────┐                                                        │
│  │ CHART_OF_ACCOUNTS│◄──────────────────────────┐                           │
│  │ (Self-Reference) │                           │                           │
│  └────────┬─────────┘                           │                           │
│           │                                     │                           │
│           │ 1:N                                 │ Parent-Child              │
│           ▼                                     │                           │
│  ┌─────────────────┐                            │                           │
│  │    LEDGERS      │────────────────────────────┘                           │
│  │ (Single Source  │                                                        │
│  │  of Truth)      │                                                        │
│  └────────┬────────┘                                                        │
│           │                                                                 │
│     ┌─────┴─────┬────────────────┐                                          │
│     │           │                │                                          │
│     ▼           ▼                ▼                                          │
│  ┌────────┐ ┌────────┐    ┌──────────────┐                                  │
│  │CUSTOMERS│ │VENDORS │    │BANK_ACCOUNTS │                                  │
│  │(1:1)   │ │(1:1)   │    │   (1:1)      │                                  │
│  └───┬────┘ └───┬────┘    └──────────────┘                                  │
│      │          │                                                           │
│      │          │                                                           │
│      ▼          ▼                                                           │
│  ┌────────────────────────────────────────┐                                 │
│  │              VOUCHERS                   │                                 │
│  │  (Sales Inv, Purchase Inv, Receipt,    │                                 │
│  │   Payment, Contra, Journal, etc.)      │                                 │
│  └──────────────────┬─────────────────────┘                                 │
│                     │                                                       │
│                     │ 1:1                                                   │
│                     ▼                                                       │
│  ┌────────────────────────────────────────┐                                 │
│  │          JOURNAL_ENTRIES               │                                 │
│  │    (Header - One per voucher)          │                                 │
│  └──────────────────┬─────────────────────┘                                 │
│                     │                                                       │
│                     │ 1:N                                                   │
│                     ▼                                                       │
│  ┌────────────────────────────────────────┐                                 │
│  │          JOURNAL_LINES                 │                                 │
│  │    (Dr/Cr entries - links to ledger)   │                                 │
│  │                                         │                                 │
│  │  ┌─────────────────────────────────┐   │                                 │
│  │  │ Line 1: Dr Customer    ₹11,800  │   │                                 │
│  │  │ Line 2: Cr Sales       ₹10,000  │   │                                 │
│  │  │ Line 3: Cr GST Output   ₹1,800  │   │                                 │
│  │  └─────────────────────────────────┘   │                                 │
│  └────────────────────────────────────────┘                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Core Tables Schema

#### 1. Companies Table
```sql
CREATE TABLE companies (
  id INT PRIMARY KEY AUTO_INCREMENT,
  company_name VARCHAR(255) NOT NULL,
  company_code VARCHAR(50) UNIQUE,
  email VARCHAR(255),
  phone VARCHAR(50),
  address TEXT,
  city VARCHAR(100),
  state VARCHAR(100),
  country VARCHAR(100) DEFAULT 'India',
  pincode VARCHAR(20),
  gstin VARCHAR(50),
  pan_number VARCHAR(20),
  currency VARCHAR(10) DEFAULT 'INR',
  financial_year_start INT DEFAULT 4, -- April
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

#### 2. Chart of Accounts Table
```sql
CREATE TABLE chart_of_accounts (
  id INT PRIMARY KEY AUTO_INCREMENT,
  company_id INT NOT NULL,
  parent_id INT, -- Self-reference for hierarchy

  account_code VARCHAR(50) NOT NULL,
  account_name VARCHAR(255) NOT NULL,

  account_type ENUM('Assets', 'Liabilities', 'Equity', 'Income', 'Expenses') NOT NULL,
  account_category VARCHAR(50), -- CurrentAssets, FixedAssets, etc.

  is_group BOOLEAN DEFAULT false,
  is_control_account BOOLEAN DEFAULT false, -- AR/AP control accounts

  level INT DEFAULT 0,

  affects_balance_sheet BOOLEAN DEFAULT true,
  affects_profit_loss BOOLEAN DEFAULT false,

  is_active BOOLEAN DEFAULT true,
  description TEXT,

  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

  FOREIGN KEY (company_id) REFERENCES companies(id) ON DELETE CASCADE,
  FOREIGN KEY (parent_id) REFERENCES chart_of_accounts(id),
  UNIQUE KEY unique_account (company_id, account_code)
);
```

#### 3. Ledgers Table (MOST IMPORTANT)
```sql
CREATE TABLE ledgers (
  id INT PRIMARY KEY AUTO_INCREMENT,
  company_id INT NOT NULL,

  ledger_code VARCHAR(50) NOT NULL,
  ledger_name VARCHAR(255) NOT NULL,

  ledger_type ENUM('Customer', 'Vendor', 'Bank', 'Cash', 'Income', 'Expense', 'Asset', 'Liability', 'Equity') NOT NULL,

  account_id INT NOT NULL, -- Link to chart_of_accounts

  entity_type ENUM('Customer', 'Vendor', 'Bank', 'Employee', 'Other'),
  entity_id INT, -- FK to entity table

  -- Opening balance (set once)
  opening_balance DECIMAL(18,2) DEFAULT 0.00,
  opening_balance_type ENUM('Debit', 'Credit') DEFAULT 'Debit',

  -- NO current_balance field - ALWAYS calculated from journal_lines

  is_control_ledger BOOLEAN DEFAULT false,
  is_system_ledger BOOLEAN DEFAULT false,
  is_active BOOLEAN DEFAULT true,

  description TEXT,

  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

  FOREIGN KEY (company_id) REFERENCES companies(id) ON DELETE CASCADE,
  FOREIGN KEY (account_id) REFERENCES chart_of_accounts(id),
  UNIQUE KEY unique_ledger (company_id, ledger_code),
  UNIQUE KEY unique_entity (company_id, entity_type, entity_id)
);
```

#### 4. Journal Entries Table
```sql
CREATE TABLE journal_entries (
  id INT PRIMARY KEY AUTO_INCREMENT,
  company_id INT NOT NULL,

  entry_number VARCHAR(100) NOT NULL,
  manual_entry_no VARCHAR(100),

  voucher_type ENUM(
    'SalesInvoice', 'SalesReturn',
    'PurchaseInvoice', 'PurchaseReturn',
    'Receipt', 'Payment',
    'Contra', 'Journal',
    'DebitNote', 'CreditNote',
    'OpeningBalance'
  ) NOT NULL,

  voucher_id INT,
  voucher_number VARCHAR(100) NOT NULL,

  entry_date DATE NOT NULL,
  narration TEXT,
  reference_number VARCHAR(100),

  -- Totals (must be equal)
  total_debit DECIMAL(18,2) DEFAULT 0.00,
  total_credit DECIMAL(18,2) DEFAULT 0.00,

  status ENUM('Draft', 'Posted', 'Reversed') DEFAULT 'Posted',

  is_opening_entry BOOLEAN DEFAULT false,
  is_closing_entry BOOLEAN DEFAULT false,
  is_reversal BOOLEAN DEFAULT false,
  reversed_entry_id INT,

  is_posted BOOLEAN DEFAULT true,
  posted_at TIMESTAMP,

  created_by INT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

  FOREIGN KEY (company_id) REFERENCES companies(id) ON DELETE CASCADE,
  FOREIGN KEY (voucher_id) REFERENCES vouchers(id),
  FOREIGN KEY (reversed_entry_id) REFERENCES journal_entries(id),
  FOREIGN KEY (created_by) REFERENCES users(id),
  UNIQUE KEY unique_entry (company_id, entry_number)
);
```

#### 5. Journal Lines Table
```sql
CREATE TABLE journal_lines (
  id INT PRIMARY KEY AUTO_INCREMENT,
  journal_entry_id INT NOT NULL,

  ledger_id INT NOT NULL, -- Link to ledger

  line_number INT DEFAULT 1,
  description TEXT,

  -- Only one should have value (other is 0)
  debit_amount DECIMAL(18,2) DEFAULT 0.00,
  credit_amount DECIMAL(18,2) DEFAULT 0.00,

  reference_type VARCHAR(50), -- SalesInvoice, PurchaseInvoice, etc.
  reference_id INT,

  cost_center VARCHAR(100),

  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (journal_entry_id) REFERENCES journal_entries(id) ON DELETE CASCADE,
  FOREIGN KEY (ledger_id) REFERENCES ledgers(id),

  INDEX idx_journal_entry (journal_entry_id),
  INDEX idx_ledger (ledger_id),
  INDEX idx_reference (reference_type, reference_id)
);
```

### Default Chart of Accounts

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DEFAULT CHART OF ACCOUNTS HIERARCHY                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1000 - ASSETS                                                              │
│  ├── 1100 - Current Assets                                                  │
│  │   ├── 1110 - Cash                                                        │
│  │   ├── 1120 - Bank Accounts (Group)                                       │
│  │   │   ├── 1121 - HDFC Bank                                              │
│  │   │   └── 1122 - ICICI Bank                                             │
│  │   ├── 1200 - Accounts Receivable [CONTROL] ◄── Customer Ledgers         │
│  │   └── 1300 - Inventory                                                   │
│  └── 1400 - Fixed Assets                                                    │
│      ├── 1410 - Furniture & Fixtures                                        │
│      └── 1420 - Computer Equipment                                          │
│                                                                             │
│  2000 - LIABILITIES                                                         │
│  ├── 2100 - Current Liabilities                                             │
│  │   ├── 2200 - Accounts Payable [CONTROL] ◄── Vendor Ledgers              │
│  │   ├── 2300 - GST Payable                                                 │
│  │   │   ├── 2310 - GST Output                                             │
│  │   │   └── 2320 - GST Input                                              │
│  │   └── 2400 - Salary Payable                                              │
│  └── 2500 - Long Term Liabilities                                           │
│      └── 2510 - Loan Payable                                                │
│                                                                             │
│  3000 - EQUITY                                                              │
│  ├── 3100 - Share Capital                                                   │
│  ├── 3200 - Retained Earnings                                               │
│  └── 3300 - Current Year Profit/Loss                                        │
│                                                                             │
│  4000 - INCOME                                                              │
│  ├── 4100 - Sales Income                                                    │
│  ├── 4200 - Sales Return (Contra)                                           │
│  └── 4300 - Other Income                                                    │
│                                                                             │
│  5000 - EXPENSES                                                            │
│  ├── 5100 - Cost of Goods Sold                                              │
│  │   ├── 5110 - Purchase Expense                                            │
│  │   └── 5120 - Purchase Return (Contra)                                    │
│  └── 5200 - Operating Expenses                                              │
│      ├── 5210 - Rent Expense                                                │
│      ├── 5220 - Salary Expense                                              │
│      ├── 5230 - Utilities Expense                                           │
│      └── 5240 - Depreciation Expense                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Backend Architecture

### Folder Structure

```
backend/
├── prisma/
│   ├── schema.prisma              # Complete Prisma schema
│   ├── seed.ts                    # Seed data (COA, system ledgers)
│   └── migrations/                # Database migrations
│
├── src/
│   ├── config/
│   │   ├── index.ts               # Central config
│   │   ├── database.ts            # Database config
│   │   └── constants.ts           # App constants
│   │
│   ├── middleware/
│   │   ├── auth.middleware.ts     # JWT authentication
│   │   ├── company.middleware.ts  # Company context
│   │   ├── role.middleware.ts     # Role-based access
│   │   ├── validate.middleware.ts # Request validation
│   │   └── error.middleware.ts    # Global error handler
│   │
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── auth.routes.ts
│   │   │   └── auth.schema.ts     # Zod schemas
│   │   │
│   │   ├── company/
│   │   │   ├── company.controller.ts
│   │   │   ├── company.service.ts
│   │   │   ├── company.routes.ts
│   │   │   └── company.schema.ts
│   │   │
│   │   ├── coa/                   # Chart of Accounts
│   │   │   ├── coa.controller.ts
│   │   │   ├── coa.service.ts
│   │   │   ├── coa.routes.ts
│   │   │   └── coa.schema.ts
│   │   │
│   │   ├── ledger/
│   │   │   ├── ledger.controller.ts
│   │   │   ├── ledger.service.ts
│   │   │   ├── ledger.routes.ts
│   │   │   └── ledger.schema.ts
│   │   │
│   │   ├── customer/
│   │   │   ├── customer.controller.ts
│   │   │   ├── customer.service.ts  # Auto-creates ledger
│   │   │   ├── customer.routes.ts
│   │   │   └── customer.schema.ts
│   │   │
│   │   ├── vendor/
│   │   │   ├── vendor.controller.ts
│   │   │   ├── vendor.service.ts    # Auto-creates ledger
│   │   │   ├── vendor.routes.ts
│   │   │   └── vendor.schema.ts
│   │   │
│   │   ├── voucher/
│   │   │   ├── voucher.controller.ts
│   │   │   ├── voucher.service.ts
│   │   │   ├── voucher.routes.ts
│   │   │   └── voucher.schema.ts
│   │   │
│   │   ├── sales-invoice/
│   │   │   ├── sales-invoice.controller.ts
│   │   │   ├── sales-invoice.service.ts
│   │   │   ├── sales-invoice.routes.ts
│   │   │   └── sales-invoice.schema.ts
│   │   │
│   │   ├── purchase-invoice/
│   │   │   ├── purchase-invoice.controller.ts
│   │   │   ├── purchase-invoice.service.ts
│   │   │   ├── purchase-invoice.routes.ts
│   │   │   └── purchase-invoice.schema.ts
│   │   │
│   │   ├── receipt/
│   │   │   ├── receipt.controller.ts
│   │   │   ├── receipt.service.ts
│   │   │   ├── receipt.routes.ts
│   │   │   └── receipt.schema.ts
│   │   │
│   │   ├── payment/
│   │   │   ├── payment.controller.ts
│   │   │   ├── payment.service.ts
│   │   │   ├── payment.routes.ts
│   │   │   └── payment.schema.ts
│   │   │
│   │   ├── inventory/
│   │   │   ├── product.controller.ts
│   │   │   ├── product.service.ts
│   │   │   ├── stock.service.ts
│   │   │   ├── inventory.routes.ts
│   │   │   └── inventory.schema.ts
│   │   │
│   │   └── reports/
│   │       ├── reports.controller.ts
│   │       ├── trial-balance.service.ts
│   │       ├── profit-loss.service.ts
│   │       ├── balance-sheet.service.ts
│   │       ├── ledger-report.service.ts
│   │       ├── outstanding.service.ts
│   │       └── reports.routes.ts
│   │
│   ├── services/                  # Shared Core Services
│   │   ├── journal.service.ts     # Journal entry creation
│   │   ├── ledger-balance.service.ts  # Balance calculation
│   │   ├── sequence.service.ts    # Voucher numbering
│   │   └── pdf.service.ts         # PDF generation
│   │
│   ├── utils/
│   │   ├── response.ts            # API response helper
│   │   ├── pagination.ts          # Pagination helper
│   │   ├── date.ts                # Date utilities
│   │   └── accounting.ts          # Accounting utilities
│   │
│   ├── types/
│   │   └── index.ts               # TypeScript types
│   │
│   ├── app.ts                     # Express app setup
│   └── server.ts                  # Server entry point
│
├── tests/
│   ├── unit/
│   └── integration/
│
├── package.json
├── tsconfig.json
├── .env.example
└── docker-compose.yml
```

### Core Services Architecture

#### Journal Service (Core Accounting Engine)

```typescript
// src/services/journal.service.ts

interface JournalLine {
  ledgerId: number;
  description?: string;
  debitAmount: number;
  creditAmount: number;
  referenceType?: string;
  referenceId?: number;
}

interface CreateJournalEntryInput {
  companyId: number;
  voucherType: VoucherType;
  voucherId: number;
  voucherNumber: string;
  entryDate: Date;
  narration?: string;
  lines: JournalLine[];
  createdBy: number;
  isOpeningEntry?: boolean;
}

class JournalService {

  // Create journal entry with validation
  async createJournalEntry(input: CreateJournalEntryInput): Promise<JournalEntry> {
    // 1. Validate: Total Debit must equal Total Credit
    const totalDebit = input.lines.reduce((sum, l) => sum + l.debitAmount, 0);
    const totalCredit = input.lines.reduce((sum, l) => sum + l.creditAmount, 0);

    if (totalDebit !== totalCredit) {
      throw new AccountingError(
        `Journal unbalanced: Debit (${totalDebit}) ≠ Credit (${totalCredit})`
      );
    }

    // 2. Generate entry number
    const entryNumber = await this.sequenceService.getNextNumber(
      input.companyId,
      'JournalEntry'
    );

    // 3. Create journal entry with lines in transaction
    return await prisma.$transaction(async (tx) => {
      const journalEntry = await tx.journal_entries.create({
        data: {
          company_id: input.companyId,
          entry_number: entryNumber,
          voucher_type: input.voucherType,
          voucher_id: input.voucherId,
          voucher_number: input.voucherNumber,
          entry_date: input.entryDate,
          narration: input.narration,
          total_debit: totalDebit,
          total_credit: totalCredit,
          is_opening_entry: input.isOpeningEntry || false,
          status: 'Posted',
          is_posted: true,
          posted_at: new Date(),
          created_by: input.createdBy,
        }
      });

      // 4. Create journal lines
      const journalLines = input.lines.map((line, index) => ({
        journal_entry_id: journalEntry.id,
        ledger_id: line.ledgerId,
        line_number: index + 1,
        description: line.description,
        debit_amount: line.debitAmount,
        credit_amount: line.creditAmount,
        reference_type: line.referenceType,
        reference_id: line.referenceId,
      }));

      await tx.journal_lines.createMany({ data: journalLines });

      return journalEntry;
    });
  }

  // Reverse a journal entry (instead of deletion)
  async reverseJournalEntry(
    entryId: number,
    reason: string,
    userId: number
  ): Promise<JournalEntry> {
    const original = await prisma.journal_entries.findUnique({
      where: { id: entryId },
      include: { journal_lines: true }
    });

    if (!original) throw new NotFoundError('Journal entry not found');
    if (original.is_reversal) throw new AccountingError('Cannot reverse a reversal entry');
    if (original.status === 'Reversed') throw new AccountingError('Entry already reversed');

    // Create reversal with swapped debits/credits
    const reversalLines = original.journal_lines.map(line => ({
      ledgerId: line.ledger_id,
      description: `Reversal: ${line.description || ''}`,
      debitAmount: Number(line.credit_amount),  // Swap
      creditAmount: Number(line.debit_amount),  // Swap
    }));

    return await prisma.$transaction(async (tx) => {
      // Create reversal entry
      const reversalEntry = await this.createJournalEntry({
        companyId: original.company_id,
        voucherType: original.voucher_type,
        voucherId: original.voucher_id,
        voucherNumber: `REV-${original.voucher_number}`,
        entryDate: new Date(),
        narration: `Reversal of ${original.entry_number}: ${reason}`,
        lines: reversalLines,
        createdBy: userId,
      });

      // Update reversal entry with is_reversal flag
      await tx.journal_entries.update({
        where: { id: reversalEntry.id },
        data: {
          is_reversal: true,
          reversed_entry_id: original.id
        }
      });

      // Mark original as reversed
      await tx.journal_entries.update({
        where: { id: entryId },
        data: { status: 'Reversed' }
      });

      return reversalEntry;
    });
  }
}
```

#### Ledger Balance Service

```typescript
// src/services/ledger-balance.service.ts

class LedgerBalanceService {

  // Get ledger balance (ALWAYS calculated from journal_lines)
  async getLedgerBalance(
    ledgerId: number,
    asOnDate?: Date
  ): Promise<LedgerBalance> {
    const ledger = await prisma.ledgers.findUnique({
      where: { id: ledgerId }
    });

    if (!ledger) throw new NotFoundError('Ledger not found');

    const dateFilter = asOnDate
      ? { entry_date: { lte: asOnDate } }
      : {};

    const result = await prisma.journal_lines.aggregate({
      where: {
        ledger_id: ledgerId,
        journal_entry: {
          status: 'Posted',
          ...dateFilter
        }
      },
      _sum: {
        debit_amount: true,
        credit_amount: true
      }
    });

    const totalDebit = Number(result._sum.debit_amount || 0);
    const totalCredit = Number(result._sum.credit_amount || 0);

    const openingBalance = ledger.opening_balance_type === 'Debit'
      ? Number(ledger.opening_balance)
      : -Number(ledger.opening_balance);

    const closingBalance = openingBalance + totalDebit - totalCredit;

    return {
      ledgerId: ledger.id,
      ledgerName: ledger.ledger_name,
      openingBalance: Number(ledger.opening_balance),
      openingBalanceType: ledger.opening_balance_type,
      totalDebit,
      totalCredit,
      closingBalance: Math.abs(closingBalance),
      closingBalanceType: closingBalance >= 0 ? 'Debit' : 'Credit'
    };
  }

  // Get customer/vendor outstanding
  async getOutstanding(
    companyId: number,
    entityType: 'Customer' | 'Vendor',
    asOnDate?: Date
  ): Promise<OutstandingReport[]> {
    const ledgers = await prisma.ledgers.findMany({
      where: {
        company_id: companyId,
        entity_type: entityType,
        is_active: true
      },
      include: {
        customer: entityType === 'Customer' ? true : false,
        vendor: entityType === 'Vendor' ? true : false,
      }
    });

    const results = await Promise.all(
      ledgers.map(async (ledger) => {
        const balance = await this.getLedgerBalance(ledger.id, asOnDate);
        return {
          ...balance,
          entityName: entityType === 'Customer'
            ? ledger.customer?.customer_name
            : ledger.vendor?.vendor_name,
          entityCode: entityType === 'Customer'
            ? ledger.customer?.customer_code
            : ledger.vendor?.vendor_code,
        };
      })
    );

    return results.filter(r => r.closingBalance > 0);
  }
}
```

---

## Frontend Architecture

### Folder Structure

```
frontend/
├── public/
│   └── favicon.ico
│
├── src/
│   ├── components/
│   │   ├── common/                # Shared components
│   │   │   ├── Button/
│   │   │   ├── Input/
│   │   │   ├── Select/
│   │   │   ├── Modal/
│   │   │   ├── Table/
│   │   │   ├── Card/
│   │   │   ├── Toast/
│   │   │   └── Loading/
│   │   │
│   │   ├── layout/                # Layout components
│   │   │   ├── MainLayout.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Header.tsx
│   │   │   └── Footer.tsx
│   │   │
│   │   ├── forms/                 # Form components
│   │   │   ├── CustomerForm.tsx
│   │   │   ├── VendorForm.tsx
│   │   │   ├── ProductForm.tsx
│   │   │   ├── InvoiceForm.tsx
│   │   │   ├── VoucherForm.tsx
│   │   │   └── JournalForm.tsx
│   │   │
│   │   └── reports/               # Report components
│   │       ├── TrialBalance.tsx
│   │       ├── ProfitLoss.tsx
│   │       ├── BalanceSheet.tsx
│   │       └── LedgerReport.tsx
│   │
│   ├── pages/
│   │   ├── auth/
│   │   │   ├── Login.tsx
│   │   │   └── Register.tsx
│   │   │
│   │   ├── dashboard/
│   │   │   └── Dashboard.tsx
│   │   │
│   │   ├── masters/
│   │   │   ├── customers/
│   │   │   │   ├── CustomerList.tsx
│   │   │   │   └── CustomerDetail.tsx
│   │   │   ├── vendors/
│   │   │   ├── products/
│   │   │   ├── coa/
│   │   │   └── ledgers/
│   │   │
│   │   ├── vouchers/
│   │   │   ├── sales-invoice/
│   │   │   ├── purchase-invoice/
│   │   │   ├── receipt/
│   │   │   ├── payment/
│   │   │   ├── contra/
│   │   │   └── journal/
│   │   │
│   │   ├── orders/
│   │   │   ├── sales-orders/
│   │   │   └── purchase-orders/
│   │   │
│   │   ├── inventory/
│   │   │   ├── stock/
│   │   │   ├── adjustments/
│   │   │   └── transfers/
│   │   │
│   │   ├── reports/
│   │   │   ├── TrialBalancePage.tsx
│   │   │   ├── ProfitLossPage.tsx
│   │   │   ├── BalanceSheetPage.tsx
│   │   │   ├── LedgerReportPage.tsx
│   │   │   ├── OutstandingPage.tsx
│   │   │   └── AgingPage.tsx
│   │   │
│   │   └── settings/
│   │       ├── CompanySettings.tsx
│   │       ├── UserManagement.tsx
│   │       ├── FiscalYear.tsx
│   │       └── TaxSettings.tsx
│   │
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   ├── useCustomers.ts
│   │   ├── useVendors.ts
│   │   ├── useLedgers.ts
│   │   ├── useVouchers.ts
│   │   └── useReports.ts
│   │
│   ├── services/
│   │   ├── api.ts                 # Axios instance
│   │   ├── auth.service.ts
│   │   ├── customer.service.ts
│   │   ├── vendor.service.ts
│   │   ├── ledger.service.ts
│   │   ├── voucher.service.ts
│   │   ├── invoice.service.ts
│   │   └── report.service.ts
│   │
│   ├── store/
│   │   ├── index.ts
│   │   ├── authSlice.ts
│   │   ├── companySlice.ts
│   │   └── uiSlice.ts
│   │
│   ├── utils/
│   │   ├── formatters.ts          # Number, date formatting
│   │   ├── validators.ts
│   │   ├── constants.ts
│   │   └── helpers.ts
│   │
│   ├── types/
│   │   ├── index.ts
│   │   ├── customer.types.ts
│   │   ├── vendor.types.ts
│   │   ├── ledger.types.ts
│   │   ├── voucher.types.ts
│   │   └── report.types.ts
│   │
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
│
├── package.json
├── vite.config.ts
├── tailwind.config.js
└── tsconfig.json
```

### State Management Structure

```typescript
// src/store/index.ts
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

interface AuthState {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  login: (credentials: LoginCredentials) => Promise<void>;
  logout: () => void;
}

interface CompanyState {
  currentCompany: Company | null;
  companies: Company[];
  selectCompany: (companyId: number) => void;
  loadCompanies: () => Promise<void>;
}

interface UIState {
  sidebarOpen: boolean;
  toggleSidebar: () => void;
  theme: 'light' | 'dark';
  setTheme: (theme: 'light' | 'dark') => void;
}

// Zustand stores
export const useAuthStore = create<AuthState>()(
  devtools(
    persist(
      (set) => ({
        user: null,
        token: null,
        isAuthenticated: false,
        login: async (credentials) => {
          const response = await authService.login(credentials);
          set({
            user: response.user,
            token: response.token,
            isAuthenticated: true,
          });
        },
        logout: () => {
          set({
            user: null,
            token: null,
            isAuthenticated: false,
          });
        },
      }),
      { name: 'auth-storage' }
    )
  )
);
```

### Component Pattern

```tsx
// src/pages/masters/customers/CustomerList.tsx
import React from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { DataTable } from '@/components/common/Table';
import { Button } from '@/components/common/Button';
import { customerService } from '@/services/customer.service';
import { CustomerForm } from '@/components/forms/CustomerForm';

export function CustomerList() {
  const queryClient = useQueryClient();
  const [isFormOpen, setFormOpen] = React.useState(false);
  const [selectedCustomer, setSelectedCustomer] = React.useState<Customer | null>(null);

  // Fetch customers
  const { data: customers, isLoading } = useQuery({
    queryKey: ['customers'],
    queryFn: customerService.getAll,
  });

  // Create/Update mutation
  const mutation = useMutation({
    mutationFn: (data: CustomerInput) =>
      selectedCustomer
        ? customerService.update(selectedCustomer.id, data)
        : customerService.create(data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['customers'] });
      setFormOpen(false);
      setSelectedCustomer(null);
    },
  });

  const columns = [
    { header: 'Code', accessorKey: 'customer_code' },
    { header: 'Name', accessorKey: 'customer_name' },
    { header: 'Phone', accessorKey: 'phone' },
    { header: 'Email', accessorKey: 'email' },
    {
      header: 'Balance',
      accessorKey: 'ledger_balance',
      cell: ({ row }) => formatCurrency(row.original.ledger_balance)
    },
    {
      header: 'Actions',
      cell: ({ row }) => (
        <div className="flex gap-2">
          <Button size="sm" onClick={() => handleEdit(row.original)}>
            Edit
          </Button>
          <Button size="sm" variant="outline" onClick={() => viewLedger(row.original)}>
            Ledger
          </Button>
        </div>
      ),
    },
  ];

  return (
    <div className="p-6">
      <div className="flex justify-between items-center mb-6">
        <h1 className="text-2xl font-bold">Customers</h1>
        <Button onClick={() => setFormOpen(true)}>Add Customer</Button>
      </div>

      <DataTable
        columns={columns}
        data={customers || []}
        isLoading={isLoading}
        pagination
        search
      />

      <CustomerForm
        open={isFormOpen}
        onClose={() => {
          setFormOpen(false);
          setSelectedCustomer(null);
        }}
        onSubmit={mutation.mutate}
        initialData={selectedCustomer}
        isLoading={mutation.isPending}
      />
    </div>
  );
}
```

---

## Core Accounting Engine

### Voucher Processing Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      VOUCHER PROCESSING FLOW                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   User Creates Sales Invoice                                                │
│         │                                                                   │
│         ▼                                                                   │
│   ┌─────────────────────────────────────────┐                              │
│   │ 1. VALIDATE INPUT                        │                              │
│   │    - Customer exists                     │                              │
│   │    - Products exist                      │                              │
│   │    - Amounts calculated correctly        │                              │
│   └──────────────────┬──────────────────────┘                              │
│                      │                                                      │
│                      ▼                                                      │
│   ┌─────────────────────────────────────────┐                              │
│   │ 2. CREATE VOUCHER                        │                              │
│   │    - Generate voucher number             │                              │
│   │    - Save voucher header                 │                              │
│   │    - Save voucher lines (products)       │                              │
│   └──────────────────┬──────────────────────┘                              │
│                      │                                                      │
│                      ▼                                                      │
│   ┌─────────────────────────────────────────┐                              │
│   │ 3. CREATE SALES INVOICE                  │                              │
│   │    - Link to voucher                     │                              │
│   │    - Save invoice details                │                              │
│   │    - Save invoice items                  │                              │
│   └──────────────────┬──────────────────────┘                              │
│                      │                                                      │
│                      ▼                                                      │
│   ┌─────────────────────────────────────────┐                              │
│   │ 4. CREATE JOURNAL ENTRY (Auto)           │                              │
│   │                                          │                              │
│   │    Journal Lines:                        │                              │
│   │    ┌────────────────────────────────┐   │                              │
│   │    │ Dr Customer Ledger    ₹11,800  │   │                              │
│   │    │ Cr Sales Income       ₹10,000  │   │                              │
│   │    │ Cr GST Output          ₹1,800  │   │                              │
│   │    └────────────────────────────────┘   │                              │
│   │                                          │                              │
│   │    Validation: Debit = Credit ✓          │                              │
│   └──────────────────┬──────────────────────┘                              │
│                      │                                                      │
│                      ▼                                                      │
│   ┌─────────────────────────────────────────┐                              │
│   │ 5. UPDATE STOCK (Reduce inventory)       │                              │
│   │    - Reduce stock in warehouse           │                              │
│   │    - Create stock movement record        │                              │
│   └──────────────────┬──────────────────────┘                              │
│                      │                                                      │
│                      ▼                                                      │
│   ┌─────────────────────────────────────────┐                              │
│   │ 6. COMMIT TRANSACTION                    │                              │
│   │    - All or nothing (ACID)               │                              │
│   └─────────────────────────────────────────┘                              │
│                                                                             │
│   Result:                                                                   │
│   - Voucher created                                                         │
│   - Sales Invoice created                                                   │
│   - Journal Entry created                                                   │
│   - Customer balance increased (via journal)                                │
│   - Stock reduced                                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Auto-Ledger Creation Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CUSTOMER CREATION WITH AUTO-LEDGER                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   User Creates Customer                                                     │
│         │                                                                   │
│         ▼                                                                   │
│   ┌─────────────────────────────────────────┐                              │
│   │ 1. VALIDATE INPUT                        │                              │
│   │    - Customer code unique                │                              │
│   │    - Required fields present             │                              │
│   └──────────────────┬──────────────────────┘                              │
│                      │                                                      │
│                      ▼                                                      │
│   ┌─────────────────────────────────────────┐                              │
│   │ 2. GET ACCOUNTS RECEIVABLE ACCOUNT       │                              │
│   │    - Find control account (is_control)   │                              │
│   │    - Account code: 1200                  │                              │
│   └──────────────────┬──────────────────────┘                              │
│                      │                                                      │
│                      ▼                                                      │
│   ┌─────────────────────────────────────────┐                              │
│   │ 3. CREATE LEDGER (Auto)                  │                              │
│   │                                          │                              │
│   │    ledger_code: CUST-001                │                              │
│   │    ledger_name: ABC Corporation          │                              │
│   │    ledger_type: Customer                 │                              │
│   │    account_id: [AR Control Account ID]   │                              │
│   │    entity_type: Customer                 │                              │
│   │    opening_balance: 0.00                 │                              │
│   │    opening_balance_type: Debit           │                              │
│   │                                          │                              │
│   └──────────────────┬──────────────────────┘                              │
│                      │                                                      │
│                      ▼                                                      │
│   ┌─────────────────────────────────────────┐                              │
│   │ 4. CREATE CUSTOMER                       │                              │
│   │                                          │                              │
│   │    ledger_id: [New Ledger ID]           │                              │
│   │    customer_code: CUST-001               │                              │
│   │    customer_name: ABC Corporation        │                              │
│   │    ... other fields                      │                              │
│   │                                          │                              │
│   └──────────────────┬──────────────────────┘                              │
│                      │                                                      │
│                      ▼                                                      │
│   ┌─────────────────────────────────────────┐                              │
│   │ 5. UPDATE LEDGER WITH ENTITY ID          │                              │
│   │                                          │                              │
│   │    entity_id: [New Customer ID]          │                              │
│   │                                          │                              │
│   └──────────────────┬──────────────────────┘                              │
│                      │                                                      │
│                      ▼                                                      │
│   ┌─────────────────────────────────────────┐                              │
│   │ 6. CREATE OPENING BALANCE ENTRY          │                              │
│   │    (If opening_balance > 0)              │                              │
│   │                                          │                              │
│   │    Dr Customer Ledger                    │                              │
│   │    Cr Opening Balance Equity             │                              │
│   │                                          │                              │
│   └─────────────────────────────────────────┘                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Security Architecture

### Authentication Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AUTHENTICATION FLOW                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────┐        ┌─────────┐        ┌─────────┐        ┌─────────┐    │
│   │ Client  │        │   API   │        │  Auth   │        │   DB    │    │
│   │         │        │ Gateway │        │ Service │        │         │    │
│   └────┬────┘        └────┬────┘        └────┬────┘        └────┬────┘    │
│        │                  │                  │                  │          │
│        │  1. Login        │                  │                  │          │
│        │─────────────────>│                  │                  │          │
│        │                  │ 2. Validate      │                  │          │
│        │                  │─────────────────>│                  │          │
│        │                  │                  │ 3. Check User    │          │
│        │                  │                  │─────────────────>│          │
│        │                  │                  │ 4. User Data     │          │
│        │                  │                  │<─────────────────│          │
│        │                  │                  │                  │          │
│        │                  │                  │ 5. Verify Pass   │          │
│        │                  │                  │ (bcrypt)         │          │
│        │                  │                  │                  │          │
│        │                  │ 6. JWT Token     │                  │          │
│        │                  │<─────────────────│                  │          │
│        │ 7. Token + User  │                  │                  │          │
│        │<─────────────────│                  │                  │          │
│        │                  │                  │                  │          │
│   ┌────┴────┐        ┌────┴────┐        ┌────┴────┐        ┌────┴────┐    │
│   │ Store   │        │         │        │         │        │         │    │
│   │ Token   │        │         │        │         │        │         │    │
│   └─────────┘        └─────────┘        └─────────┘        └─────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Role-Based Access Control

```typescript
// Permission Matrix

const PERMISSIONS = {
  SUPERADMIN: {
    companies: ['create', 'read', 'update', 'delete'],
    users: ['create', 'read', 'update', 'delete'],
    coa: ['create', 'read', 'update', 'delete'],
    ledgers: ['create', 'read', 'update', 'delete'],
    customers: ['create', 'read', 'update', 'delete'],
    vendors: ['create', 'read', 'update', 'delete'],
    vouchers: ['create', 'read', 'update', 'delete', 'post', 'reverse'],
    reports: ['read', 'export'],
    settings: ['read', 'update'],
  },
  ADMIN: {
    companies: ['read', 'update'],
    users: ['create', 'read', 'update'],
    coa: ['create', 'read', 'update'],
    ledgers: ['create', 'read', 'update'],
    customers: ['create', 'read', 'update', 'delete'],
    vendors: ['create', 'read', 'update', 'delete'],
    vouchers: ['create', 'read', 'update', 'post', 'reverse'],
    reports: ['read', 'export'],
    settings: ['read', 'update'],
  },
  ACCOUNTANT: {
    coa: ['read'],
    ledgers: ['read'],
    customers: ['create', 'read', 'update'],
    vendors: ['create', 'read', 'update'],
    vouchers: ['create', 'read', 'update', 'post'],
    reports: ['read', 'export'],
  },
  USER: {
    customers: ['read'],
    vendors: ['read'],
    vouchers: ['create', 'read'],
    reports: ['read'],
  },
  VIEWER: {
    customers: ['read'],
    vendors: ['read'],
    vouchers: ['read'],
    reports: ['read'],
  },
};
```

---

## Deployment Architecture

### Docker Compose Setup

```yaml
# docker-compose.yml
version: '3.8'

services:
  # MySQL Database
  mysql:
    image: mysql:8.0
    container_name: accounting-mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - accounting-network

  # Backend API
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: accounting-backend
    restart: unless-stopped
    environment:
      NODE_ENV: production
      DATABASE_URL: mysql://${MYSQL_USER}:${MYSQL_PASSWORD}@mysql:3306/${MYSQL_DATABASE}
      JWT_SECRET: ${JWT_SECRET}
      PORT: 3000
    ports:
      - "3000:3000"
    depends_on:
      - mysql
    networks:
      - accounting-network

  # Frontend
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: accounting-frontend
    restart: unless-stopped
    environment:
      VITE_API_URL: ${API_URL}
    ports:
      - "80:80"
    depends_on:
      - backend
    networks:
      - accounting-network

  # Redis (for caching - optional)
  redis:
    image: redis:7-alpine
    container_name: accounting-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - accounting-network

networks:
  accounting-network:
    driver: bridge

volumes:
  mysql_data:
  redis_data:
```

### Production Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       PRODUCTION DEPLOYMENT                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                        LOAD BALANCER                                 │  │
│   │                    (Nginx / AWS ALB)                                │  │
│   └──────────────────────────┬──────────────────────────────────────────┘  │
│                              │                                              │
│              ┌───────────────┼───────────────┐                              │
│              │               │               │                              │
│              ▼               ▼               ▼                              │
│   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                       │
│   │  Frontend    │ │  Frontend    │ │  Frontend    │                       │
│   │  (CDN/S3)    │ │  (CDN/S3)    │ │  (CDN/S3)    │                       │
│   └──────────────┘ └──────────────┘ └──────────────┘                       │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                        API GATEWAY                                   │  │
│   │              (Rate Limiting, Authentication)                        │  │
│   └──────────────────────────┬──────────────────────────────────────────┘  │
│                              │                                              │
│              ┌───────────────┼───────────────┐                              │
│              │               │               │                              │
│              ▼               ▼               ▼                              │
│   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                       │
│   │  Backend     │ │  Backend     │ │  Backend     │                       │
│   │  Instance 1  │ │  Instance 2  │ │  Instance 3  │                       │
│   └──────┬───────┘ └──────┬───────┘ └──────┬───────┘                       │
│          │                │                │                                │
│          └────────────────┼────────────────┘                                │
│                           │                                                 │
│              ┌────────────┼────────────┐                                    │
│              │            │            │                                    │
│              ▼            ▼            ▼                                    │
│   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                       │
│   │    MySQL     │ │    Redis     │ │     S3       │                       │
│   │   Primary    │ │   Cluster    │ │   Storage    │                       │
│   └──────┬───────┘ └──────────────┘ └──────────────┘                       │
│          │                                                                  │
│          ▼                                                                  │
│   ┌──────────────┐                                                          │
│   │    MySQL     │                                                          │
│   │   Replica    │                                                          │
│   └──────────────┘                                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Single Ledger Table** | Unified source of truth, eliminates balance sync issues |
| **No Stored Balances** | Prevents data inconsistency, always accurate |
| **Voucher → Journal Flow** | Clear audit trail, proper accounting |
| **Immutable Journal Entries** | Audit compliance, prevents fraud |
| **Control Accounts** | Professional COA structure, proper reporting |
| **Auto-Ledger Creation** | Ensures every entity has a ledger |
| **Orders Don't Affect Accounting** | Proper separation of commitment vs actual |

---

*This architecture document provides the foundation for building a scalable, maintainable accounting system.*
