# Task Master - Implementation Guide

## Professional Bookkeeper Accounting System - Step-by-Step Development

---

## Table of Contents

1. [Implementation Phases Overview](#implementation-phases-overview)
2. [Phase 1: Project Setup & Foundation](#phase-1-project-setup--foundation)
3. [Phase 2: Database & Core Models](#phase-2-database--core-models)
4. [Phase 3: Authentication & Authorization](#phase-3-authentication--authorization)
5. [Phase 4: Masters Module](#phase-4-masters-module)
6. [Phase 5: Accounting Engine](#phase-5-accounting-engine)
7. [Phase 6: Vouchers & Transactions](#phase-6-vouchers--transactions)
8. [Phase 7: Reports Module](#phase-7-reports-module)
9. [Phase 8: Frontend Development](#phase-8-frontend-development)
10. [Phase 9: Testing & Optimization](#phase-9-testing--optimization)
11. [Phase 10: Deployment](#phase-10-deployment)
12. [Complete Task Checklist](#complete-task-checklist)

---

## Implementation Phases Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       IMPLEMENTATION ROADMAP                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PHASE 1: Setup ──────► PHASE 2: Database ──────► PHASE 3: Auth           │
│                                                                             │
│   PHASE 4: Masters ────► PHASE 5: Accounting ────► PHASE 6: Vouchers       │
│                                                                             │
│   PHASE 7: Reports ────► PHASE 8: Frontend ──────► PHASE 9: Testing        │
│                                                                             │
│   PHASE 10: Deployment                                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Phase 1: Project Setup & Foundation

### 1.1 Backend Project Initialization

#### Task 1.1.1: Create Project Structure
```bash
# Create main project directory
mkdir -p accounting-system/{backend,frontend,docs}
cd accounting-system/backend

# Initialize Node.js project
npm init -y
```

#### Task 1.1.2: Install Backend Dependencies
```bash
# Core dependencies
npm install express cors helmet morgan dotenv
npm install prisma @prisma/client
npm install jsonwebtoken bcryptjs
npm install zod dayjs uuid multer

# Dev dependencies
npm install -D typescript ts-node nodemon @types/node
npm install -D @types/express @types/cors @types/jsonwebtoken
npm install -D @types/bcryptjs @types/multer @types/uuid
npm install -D eslint prettier jest @types/jest ts-jest supertest
```

#### Task 1.1.3: TypeScript Configuration
**File: `backend/tsconfig.json`**
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "sourceMap": true,
    "baseUrl": "./src",
    "paths": {
      "@/*": ["./*"],
      "@config/*": ["./config/*"],
      "@modules/*": ["./modules/*"],
      "@services/*": ["./services/*"],
      "@utils/*": ["./utils/*"],
      "@middleware/*": ["./middleware/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

#### Task 1.1.4: Package.json Scripts
```json
{
  "scripts": {
    "dev": "nodemon --exec ts-node src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "db:generate": "prisma generate",
    "db:migrate": "prisma migrate dev",
    "db:push": "prisma db push",
    "db:seed": "ts-node prisma/seed.ts",
    "db:studio": "prisma studio",
    "test": "jest",
    "lint": "eslint src/**/*.ts",
    "format": "prettier --write src/**/*.ts"
  }
}
```

#### Task 1.1.5: Environment Configuration
**File: `backend/.env.example`**
```env
# Server
NODE_ENV=development
PORT=3000
API_PREFIX=/api/v1

# Database
DATABASE_URL="mysql://root:password@localhost:3306/accounting_db"

# JWT
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRES_IN=1d
JWT_REFRESH_EXPIRES_IN=7d

# Cors
CORS_ORIGIN=http://localhost:5173

# Pagination
DEFAULT_PAGE_SIZE=20
MAX_PAGE_SIZE=100
```

#### Task 1.1.6: Create Backend Folder Structure
```bash
mkdir -p src/{config,middleware,modules,services,utils,types}
mkdir -p src/modules/{auth,company,coa,ledger,customer,vendor}
mkdir -p src/modules/{product,voucher,sales-invoice,purchase-invoice}
mkdir -p src/modules/{receipt,payment,journal,reports}
mkdir -p prisma/migrations
mkdir -p tests/{unit,integration}
```

---

### 1.2 Frontend Project Initialization

#### Task 1.2.1: Create Vite React Project
```bash
cd ../frontend
npm create vite@latest . -- --template react-ts
npm install
```

#### Task 1.2.2: Install Frontend Dependencies
```bash
# UI & State
npm install @tanstack/react-query @tanstack/react-table
npm install react-router-dom axios zustand
npm install react-hook-form @hookform/resolvers zod
npm install dayjs numeral lucide-react
npm install tailwindcss postcss autoprefixer

# Initialize Tailwind
npx tailwindcss init -p
```

#### Task 1.2.3: Tailwind Configuration
**File: `frontend/tailwind.config.js`**
```javascript
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eff6ff',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
        },
      },
    },
  },
  plugins: [],
}
```

#### Task 1.2.4: Create Frontend Folder Structure
```bash
mkdir -p src/{components,pages,hooks,services,store,utils,types}
mkdir -p src/components/{common,layout,forms,reports}
mkdir -p src/pages/{auth,dashboard,masters,vouchers,reports,settings}
```

---

### 1.3 Docker Setup

#### Task 1.3.1: Docker Compose
**File: `docker-compose.yml`**
```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: accounting-mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: accounting_db
      MYSQL_USER: accounting_user
      MYSQL_PASSWORD: accounting_pass
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

  backend:
    build: ./backend
    container_name: accounting-backend
    ports:
      - "3000:3000"
    depends_on:
      - mysql
    environment:
      DATABASE_URL: mysql://accounting_user:accounting_pass@mysql:3306/accounting_db

  frontend:
    build: ./frontend
    container_name: accounting-frontend
    ports:
      - "80:80"
    depends_on:
      - backend

volumes:
  mysql_data:
```

---

## Phase 2: Database & Core Models

### 2.1 Prisma Schema Setup

#### Task 2.1.1: Initialize Prisma
```bash
cd backend
npx prisma init
```

#### Task 2.1.2: Create Complete Prisma Schema
Create the full schema with all models:
- companies
- users
- fiscal_years
- chart_of_accounts
- ledgers
- journal_entries
- journal_lines
- customers
- vendors
- bank_accounts
- vouchers
- voucher_lines
- products
- warehouses
- sales_orders, sales_invoices, sales_returns
- purchase_orders, purchase_invoices, purchase_returns

#### Task 2.1.3: Run Migration
```bash
npx prisma migrate dev --name init
```

#### Task 2.1.4: Create Seed Data
**File: `backend/prisma/seed.ts`**
- Default Chart of Accounts
- Demo company
- Admin user
- Default voucher sequences

#### Task 2.1.5: Run Seed
```bash
npm run db:seed
```

---

## Phase 3: Authentication & Authorization

### 3.1 Authentication System

#### Task 3.1.1: Config File
**File: `src/config/index.ts`**
```typescript
import dotenv from 'dotenv';
dotenv.config();

export const config = {
  env: process.env.NODE_ENV || 'development',
  port: parseInt(process.env.PORT || '3000', 10),
  jwt: {
    secret: process.env.JWT_SECRET!,
    expiresIn: process.env.JWT_EXPIRES_IN || '1d',
  },
  database: {
    url: process.env.DATABASE_URL!,
  },
};
```

#### Task 3.1.2: Auth Middleware
**File: `src/middleware/auth.middleware.ts`**
```typescript
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';
import { config } from '@/config';

export const authMiddleware = (req: Request, res: Response, next: NextFunction) => {
  const token = req.headers.authorization?.split(' ')[1];

  if (!token) {
    return res.status(401).json({ success: false, message: 'Unauthorized' });
  }

  try {
    const decoded = jwt.verify(token, config.jwt.secret);
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(401).json({ success: false, message: 'Invalid token' });
  }
};
```

#### Task 3.1.3: Auth Service
**File: `src/modules/auth/auth.service.ts`**
- register() - Create user and company
- login() - Validate and return JWT
- refreshToken() - Generate new token
- changePassword() - Update password

#### Task 3.1.4: Auth Routes
**File: `src/modules/auth/auth.routes.ts`**
```typescript
import { Router } from 'express';
import { AuthController } from './auth.controller';

const router = Router();
const controller = new AuthController();

router.post('/register', controller.register);
router.post('/login', controller.login);
router.post('/refresh-token', controller.refreshToken);
router.get('/me', authMiddleware, controller.getMe);
router.post('/logout', authMiddleware, controller.logout);

export default router;
```

#### Task 3.1.5: Role Middleware
**File: `src/middleware/role.middleware.ts`**
```typescript
export const roleMiddleware = (...allowedRoles: string[]) => {
  return (req: Request, res: Response, next: NextFunction) => {
    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({ success: false, message: 'Forbidden' });
    }
    next();
  };
};
```

---

## Phase 4: Masters Module

### 4.1 Chart of Accounts

#### Task 4.1.1: COA Service
**File: `src/modules/coa/coa.service.ts`**
- getAll() - List with hierarchy
- getById() - Get single account
- create() - Create new account
- update() - Update account
- delete() - Soft delete (check for ledgers)

#### Task 4.1.2: COA Routes
```
GET    /api/v1/coa          - List all accounts
GET    /api/v1/coa/tree     - Get hierarchy tree
GET    /api/v1/coa/:id      - Get single account
POST   /api/v1/coa          - Create account
PUT    /api/v1/coa/:id      - Update account
DELETE /api/v1/coa/:id      - Delete account
```

### 4.2 Ledger Management

#### Task 4.2.1: Ledger Service
**File: `src/modules/ledger/ledger.service.ts`**
- getAll() - List with balance calculation
- getById() - Get with balance
- create() - Create ledger
- getBalance() - Calculate from journal_lines
- getReport() - Ledger statement

#### Task 4.2.2: Balance Calculation
```typescript
async getLedgerBalance(ledgerId: number, asOnDate?: Date) {
  const ledger = await prisma.ledgers.findUnique({ where: { id: ledgerId } });

  const result = await prisma.journal_lines.aggregate({
    where: {
      ledger_id: ledgerId,
      journal_entry: { status: 'Posted', entry_date: { lte: asOnDate } }
    },
    _sum: { debit_amount: true, credit_amount: true }
  });

  const totalDebit = Number(result._sum.debit_amount || 0);
  const totalCredit = Number(result._sum.credit_amount || 0);
  const opening = ledger.opening_balance_type === 'Debit'
    ? Number(ledger.opening_balance)
    : -Number(ledger.opening_balance);

  return opening + totalDebit - totalCredit;
}
```

### 4.3 Customer Module (with Auto-Ledger)

#### Task 4.3.1: Customer Service
**File: `src/modules/customer/customer.service.ts`**
```typescript
async createCustomer(data: CreateCustomerInput) {
  return await prisma.$transaction(async (tx) => {
    // 1. Get Accounts Receivable control account
    const arAccount = await tx.chart_of_accounts.findFirst({
      where: {
        company_id: data.companyId,
        is_control_account: true,
        account_code: '1200' // AR
      }
    });

    // 2. Create ledger for customer
    const ledger = await tx.ledgers.create({
      data: {
        company_id: data.companyId,
        ledger_code: `CUST-${data.customerCode}`,
        ledger_name: data.customerName,
        ledger_type: 'Customer',
        account_id: arAccount.id,
        entity_type: 'Customer',
        opening_balance: data.openingBalance || 0,
        opening_balance_type: data.openingBalanceType || 'Debit',
      }
    });

    // 3. Create customer linked to ledger
    const customer = await tx.customers.create({
      data: {
        company_id: data.companyId,
        ledger_id: ledger.id,
        customer_code: data.customerCode,
        customer_name: data.customerName,
        ...data
      }
    });

    // 4. Update ledger with entity_id
    await tx.ledgers.update({
      where: { id: ledger.id },
      data: { entity_id: customer.id }
    });

    return customer;
  });
}
```

#### Task 4.3.2: Customer Routes
```
GET    /api/v1/customers              - List customers
GET    /api/v1/customers/:id          - Get customer detail
POST   /api/v1/customers              - Create customer (auto-ledger)
PUT    /api/v1/customers/:id          - Update customer
DELETE /api/v1/customers/:id          - Soft delete
GET    /api/v1/customers/:id/ledger   - Get ledger report
GET    /api/v1/customers/:id/outstanding - Get outstanding
```

### 4.4 Vendor Module (with Auto-Ledger)

#### Task 4.4.1: Vendor Service
Same pattern as Customer but:
- Link to Accounts Payable (code: 2200)
- entity_type: 'Vendor'
- ledger_type: 'Vendor'

#### Task 4.4.2: Vendor Routes
```
GET    /api/v1/vendors              - List vendors
GET    /api/v1/vendors/:id          - Get vendor detail
POST   /api/v1/vendors              - Create vendor (auto-ledger)
PUT    /api/v1/vendors/:id          - Update vendor
DELETE /api/v1/vendors/:id          - Soft delete
GET    /api/v1/vendors/:id/ledger   - Get ledger report
GET    /api/v1/vendors/:id/outstanding - Get outstanding
```

### 4.5 Product & Inventory

#### Task 4.5.1: Product Service
- CRUD operations
- Stock tracking
- Category management

#### Task 4.5.2: Warehouse Service
- CRUD operations
- Stock by warehouse

---

## Phase 5: Accounting Engine (CORE)

### 5.1 Journal Entry Service (Most Critical)

#### Task 5.1.1: Journal Service
**File: `src/services/journal.service.ts`**
```typescript
interface JournalLine {
  ledgerId: number;
  description?: string;
  debitAmount: number;
  creditAmount: number;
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
}

class JournalService {
  async createJournalEntry(input: CreateJournalEntryInput) {
    // 1. Validate: Debit = Credit
    const totalDebit = input.lines.reduce((sum, l) => sum + l.debitAmount, 0);
    const totalCredit = input.lines.reduce((sum, l) => sum + l.creditAmount, 0);

    if (Math.abs(totalDebit - totalCredit) > 0.01) {
      throw new Error(`Journal unbalanced: Dr ${totalDebit} ≠ Cr ${totalCredit}`);
    }

    // 2. Generate entry number
    const entryNumber = await this.getNextEntryNumber(input.companyId);

    // 3. Create in transaction
    return await prisma.$transaction(async (tx) => {
      const entry = await tx.journal_entries.create({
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
          status: 'Posted',
          is_posted: true,
          posted_at: new Date(),
          created_by: input.createdBy,
        }
      });

      // 4. Create lines
      const lines = input.lines.map((line, idx) => ({
        journal_entry_id: entry.id,
        ledger_id: line.ledgerId,
        line_number: idx + 1,
        description: line.description,
        debit_amount: line.debitAmount,
        credit_amount: line.creditAmount,
      }));

      await tx.journal_lines.createMany({ data: lines });

      return entry;
    });
  }

  async reverseJournalEntry(entryId: number, reason: string, userId: number) {
    const original = await prisma.journal_entries.findUnique({
      where: { id: entryId },
      include: { journal_lines: true }
    });

    if (!original) throw new Error('Entry not found');
    if (original.status === 'Reversed') throw new Error('Already reversed');

    // Create reversal with swapped Dr/Cr
    const reversalLines = original.journal_lines.map(line => ({
      ledgerId: line.ledger_id,
      description: `Reversal: ${line.description || ''}`,
      debitAmount: Number(line.credit_amount),
      creditAmount: Number(line.debit_amount),
    }));

    return await prisma.$transaction(async (tx) => {
      // Create reversal
      const reversal = await this.createJournalEntry({
        companyId: original.company_id,
        voucherType: original.voucher_type,
        voucherId: original.voucher_id,
        voucherNumber: `REV-${original.voucher_number}`,
        entryDate: new Date(),
        narration: `Reversal: ${reason}`,
        lines: reversalLines,
        createdBy: userId,
      });

      // Mark original as reversed
      await tx.journal_entries.update({
        where: { id: entryId },
        data: { status: 'Reversed' }
      });

      return reversal;
    });
  }
}
```

### 5.2 Sequence Service

#### Task 5.2.1: Voucher Numbering
**File: `src/services/sequence.service.ts`**
```typescript
class SequenceService {
  async getNextNumber(companyId: number, voucherType: VoucherType): Promise<string> {
    const fiscalYear = await this.getCurrentFiscalYear(companyId);

    const sequence = await prisma.voucher_sequences.upsert({
      where: {
        company_id_voucher_type_fiscal_year: {
          company_id: companyId,
          voucher_type: voucherType,
          fiscal_year: fiscalYear,
        }
      },
      update: {
        current_number: { increment: 1 }
      },
      create: {
        company_id: companyId,
        voucher_type: voucherType,
        prefix: this.getPrefix(voucherType),
        current_number: 1,
        fiscal_year: fiscalYear,
      }
    });

    return `${sequence.prefix}${fiscalYear}-${String(sequence.current_number).padStart(4, '0')}`;
  }

  private getPrefix(type: VoucherType): string {
    const prefixes = {
      SalesInvoice: 'SI-',
      SalesReturn: 'SR-',
      PurchaseInvoice: 'PI-',
      PurchaseReturn: 'PR-',
      Receipt: 'RV-',
      Payment: 'PV-',
      Contra: 'CV-',
      Journal: 'JV-',
    };
    return prefixes[type] || 'V-';
  }
}
```

---

## Phase 6: Vouchers & Transactions

### 6.1 Sales Invoice

#### Task 6.1.1: Sales Invoice Service
**File: `src/modules/sales-invoice/sales-invoice.service.ts`**
```typescript
async createSalesInvoice(data: CreateSalesInvoiceInput) {
  return await prisma.$transaction(async (tx) => {
    // 1. Get customer's ledger
    const customer = await tx.customers.findUnique({
      where: { id: data.customerId },
      include: { ledger: true }
    });

    // 2. Get sales income ledger
    const salesLedger = await tx.ledgers.findFirst({
      where: { company_id: data.companyId, ledger_code: 'SALES' }
    });

    // 3. Get GST output ledger (if applicable)
    const gstLedger = await tx.ledgers.findFirst({
      where: { company_id: data.companyId, ledger_code: 'GST-OUT' }
    });

    // 4. Generate invoice number
    const invoiceNumber = await sequenceService.getNextNumber(
      data.companyId, 'SalesInvoice'
    );

    // 5. Create voucher
    const voucher = await tx.vouchers.create({
      data: {
        company_id: data.companyId,
        voucher_type: 'SalesInvoice',
        voucher_number: invoiceNumber,
        voucher_date: data.invoiceDate,
        party_type: 'Customer',
        party_ledger_id: customer.ledger_id,
        subtotal: data.subtotal,
        tax_amount: data.taxAmount,
        total_amount: data.totalAmount,
        status: 'Posted',
        is_posted: true,
        created_by: data.createdBy,
      }
    });

    // 6. Create sales invoice
    const invoice = await tx.sales_invoices.create({
      data: {
        company_id: data.companyId,
        customer_id: data.customerId,
        voucher_id: voucher.id,
        invoice_number: invoiceNumber,
        invoice_date: data.invoiceDate,
        due_date: data.dueDate,
        subtotal: data.subtotal,
        tax_amount: data.taxAmount,
        total_amount: data.totalAmount,
      }
    });

    // 7. Create invoice items
    await tx.sales_invoice_items.createMany({
      data: data.items.map((item, idx) => ({
        invoice_id: invoice.id,
        product_id: item.productId,
        warehouse_id: item.warehouseId,
        line_number: idx + 1,
        item_name: item.itemName,
        quantity: item.quantity,
        rate: item.rate,
        amount: item.amount,
        tax_rate: item.taxRate,
        tax_amount: item.taxAmount,
      }))
    });

    // 8. Create journal entry
    // Dr Customer Ledger (Total Amount)
    // Cr Sales Income (Subtotal)
    // Cr GST Output (Tax Amount)
    const journalLines = [
      {
        ledgerId: customer.ledger_id,
        description: `Invoice ${invoiceNumber}`,
        debitAmount: Number(data.totalAmount),
        creditAmount: 0,
      },
      {
        ledgerId: salesLedger.id,
        description: `Invoice ${invoiceNumber}`,
        debitAmount: 0,
        creditAmount: Number(data.subtotal),
      },
    ];

    if (data.taxAmount > 0) {
      journalLines.push({
        ledgerId: gstLedger.id,
        description: `GST on ${invoiceNumber}`,
        debitAmount: 0,
        creditAmount: Number(data.taxAmount),
      });
    }

    await journalService.createJournalEntry({
      companyId: data.companyId,
      voucherType: 'SalesInvoice',
      voucherId: voucher.id,
      voucherNumber: invoiceNumber,
      entryDate: data.invoiceDate,
      narration: `Sales Invoice to ${customer.customer_name}`,
      lines: journalLines,
      createdBy: data.createdBy,
    });

    return invoice;
  });
}
```

### 6.2 Purchase Invoice

#### Task 6.2.1: Purchase Invoice Service
```typescript
// Journal Entry:
// Dr Purchase Expense (Subtotal)
// Dr GST Input (Tax Amount)
// Cr Vendor Ledger (Total Amount)
```

### 6.3 Receipt Voucher

#### Task 6.3.1: Receipt Service
```typescript
async createReceipt(data: CreateReceiptInput) {
  // Journal Entry:
  // Dr Cash/Bank Ledger (Amount)
  // Cr Customer Ledger (Amount)

  const journalLines = [
    {
      ledgerId: data.cashBankLedgerId,
      description: `Receipt from ${customerName}`,
      debitAmount: data.amount,
      creditAmount: 0,
    },
    {
      ledgerId: customer.ledger_id,
      description: `Receipt ${voucherNumber}`,
      debitAmount: 0,
      creditAmount: data.amount,
    },
  ];
}
```

### 6.4 Payment Voucher

#### Task 6.4.1: Payment Service
```typescript
// Journal Entry:
// Dr Vendor Ledger (Amount)
// Cr Cash/Bank Ledger (Amount)
```

### 6.5 Contra Voucher

#### Task 6.5.1: Contra Service
```typescript
async createContra(data: CreateContraInput) {
  // Validate: Both ledgers must be Cash or Bank
  const fromLedger = await getLedger(data.fromLedgerId);
  const toLedger = await getLedger(data.toLedgerId);

  if (!['Cash', 'Bank'].includes(fromLedger.ledger_type) ||
      !['Cash', 'Bank'].includes(toLedger.ledger_type)) {
    throw new Error('Contra only between Cash/Bank accounts');
  }

  // Journal Entry:
  // Dr To Ledger (Amount)
  // Cr From Ledger (Amount)
}
```

### 6.6 Journal Voucher

#### Task 6.6.1: Journal Voucher Service
```typescript
// Flexible entries - user provides Dr/Cr lines
// Validate: Total Dr = Total Cr
```

---

## Phase 7: Reports Module

### 7.1 Financial Reports

#### Task 7.1.1: Trial Balance
**File: `src/modules/reports/trial-balance.service.ts`**
```typescript
async getTrialBalance(companyId: number, asOnDate: Date) {
  const ledgers = await prisma.ledgers.findMany({
    where: { company_id: companyId, is_active: true },
    include: {
      journal_lines: {
        where: {
          journal_entry: {
            status: 'Posted',
            entry_date: { lte: asOnDate }
          }
        }
      }
    }
  });

  const result = ledgers.map(ledger => {
    const totalDebit = ledger.journal_lines.reduce(
      (sum, jl) => sum + Number(jl.debit_amount), 0
    );
    const totalCredit = ledger.journal_lines.reduce(
      (sum, jl) => sum + Number(jl.credit_amount), 0
    );

    const opening = ledger.opening_balance_type === 'Debit'
      ? Number(ledger.opening_balance)
      : -Number(ledger.opening_balance);

    const closing = opening + totalDebit - totalCredit;

    return {
      ledger_name: ledger.ledger_name,
      ledger_type: ledger.ledger_type,
      debit: closing > 0 ? closing : 0,
      credit: closing < 0 ? Math.abs(closing) : 0,
    };
  });

  const totals = result.reduce(
    (acc, r) => ({
      debit: acc.debit + r.debit,
      credit: acc.credit + r.credit,
    }),
    { debit: 0, credit: 0 }
  );

  return { ledgers: result, totals, is_balanced: Math.abs(totals.debit - totals.credit) < 0.01 };
}
```

#### Task 7.1.2: Profit & Loss
```typescript
async getProfitLoss(companyId: number, fromDate: Date, toDate: Date) {
  // Get Income ledgers (type = Income)
  // Get Expense ledgers (type = Expenses)
  // Calculate totals from journal_lines
  // Net Profit = Income - Expenses
}
```

#### Task 7.1.3: Balance Sheet
```typescript
async getBalanceSheet(companyId: number, asOnDate: Date) {
  // Assets = Ledgers where account_type = Assets
  // Liabilities = Ledgers where account_type = Liabilities
  // Equity = Ledgers where account_type = Equity + Current Year P/L
  // Assets = Liabilities + Equity
}
```

### 7.2 Party Reports

#### Task 7.2.1: Customer Outstanding
```typescript
async getCustomerOutstanding(companyId: number, asOnDate: Date) {
  const customers = await prisma.customers.findMany({
    where: { company_id: companyId, is_active: true },
    include: { ledger: true }
  });

  return Promise.all(customers.map(async (customer) => {
    const balance = await ledgerService.getLedgerBalance(
      customer.ledger_id, asOnDate
    );
    return {
      customer_name: customer.customer_name,
      outstanding: balance > 0 ? balance : 0,
    };
  }));
}
```

#### Task 7.2.2: Vendor Outstanding
Same pattern for vendors.

#### Task 7.2.3: Aging Report
```typescript
async getAgingReport(companyId: number, type: 'customer' | 'vendor', asOnDate: Date) {
  // Group outstanding by age buckets:
  // Current, 1-30 days, 31-60 days, 61-90 days, 90+ days
}
```

### 7.3 Other Reports

#### Task 7.3.1: Ledger Report
#### Task 7.3.2: Day Book
#### Task 7.3.3: Cash/Bank Book

---

## Phase 8: Frontend Development

### 8.1 Setup & Layout

#### Task 8.1.1: Router Setup
**File: `src/App.tsx`**
```tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        <Routes>
          <Route path="/login" element={<Login />} />
          <Route path="/" element={<MainLayout />}>
            <Route index element={<Dashboard />} />
            <Route path="customers" element={<CustomerList />} />
            <Route path="vendors" element={<VendorList />} />
            <Route path="sales-invoices" element={<SalesInvoiceList />} />
            <Route path="reports/*" element={<ReportsRoutes />} />
          </Route>
        </Routes>
      </BrowserRouter>
    </QueryClientProvider>
  );
}
```

#### Task 8.1.2: Layout Components
- MainLayout (with Sidebar)
- Sidebar
- Header
- Footer

### 8.2 Common Components

#### Task 8.2.1: UI Components
- Button
- Input
- Select
- Modal
- Table (with pagination)
- Card
- Toast notifications
- Loading spinner

### 8.3 Auth Pages

#### Task 8.3.1: Login Page
#### Task 8.3.2: Register Page

### 8.4 Master Pages

#### Task 8.4.1: Customer Module
- CustomerList.tsx
- CustomerForm.tsx
- CustomerDetail.tsx

#### Task 8.4.2: Vendor Module
#### Task 8.4.3: Product Module
#### Task 8.4.4: COA Module

### 8.5 Voucher Pages

#### Task 8.5.1: Sales Invoice
- SalesInvoiceList.tsx
- SalesInvoiceForm.tsx (with line items)

#### Task 8.5.2: Purchase Invoice
#### Task 8.5.3: Receipt Voucher
#### Task 8.5.4: Payment Voucher

### 8.6 Report Pages

#### Task 8.6.1: Trial Balance Page
#### Task 8.6.2: Profit & Loss Page
#### Task 8.6.3: Balance Sheet Page
#### Task 8.6.4: Ledger Report Page
#### Task 8.6.5: Outstanding Report Page

---

## Phase 9: Testing & Optimization

### 9.1 Backend Tests

#### Task 9.1.1: Unit Tests
- Journal service tests
- Balance calculation tests
- Validation tests

#### Task 9.1.2: Integration Tests
- API endpoint tests
- Database transaction tests

### 9.2 Frontend Tests

#### Task 9.2.1: Component Tests
#### Task 9.2.2: Integration Tests

### 9.3 Performance Optimization

#### Task 9.3.1: Database Indexing
#### Task 9.3.2: Query Optimization
#### Task 9.3.3: Caching Strategy

---

## Phase 10: Deployment

### 10.1 Docker Deployment

#### Task 10.1.1: Build Docker Images
```bash
docker-compose build
```

#### Task 10.1.2: Run Containers
```bash
docker-compose up -d
```

### 10.2 CI/CD Pipeline

#### Task 10.2.1: GitHub Actions
**File: `.github/workflows/deploy.yml`**

---

## Complete Task Checklist

### Phase 1: Setup
- [ ] Initialize backend project
- [ ] Install dependencies
- [ ] Create TypeScript config
- [ ] Create folder structure
- [ ] Setup environment variables
- [ ] Initialize frontend project
- [ ] Configure Tailwind
- [ ] Create Docker setup

### Phase 2: Database
- [ ] Create Prisma schema (all models)
- [ ] Create seed data
- [ ] Run migrations
- [ ] Test database connection

### Phase 3: Authentication
- [ ] Create auth middleware
- [ ] Create auth service (login, register)
- [ ] Create auth routes
- [ ] Implement role-based access
- [ ] Create company context middleware

### Phase 4: Masters
- [ ] Chart of Accounts CRUD
- [ ] Ledger management with balance calculation
- [ ] Customer CRUD (with auto-ledger)
- [ ] Vendor CRUD (with auto-ledger)
- [ ] Product CRUD
- [ ] Category & Unit management
- [ ] Warehouse management
- [ ] Bank Account management

### Phase 5: Accounting Engine
- [ ] Journal entry service
- [ ] Double-entry validation
- [ ] Ledger balance calculation
- [ ] Sequence number generation
- [ ] Journal reversal service

### Phase 6: Vouchers
- [ ] Sales Invoice (with journal entry)
- [ ] Sales Return (with journal entry)
- [ ] Purchase Invoice (with journal entry)
- [ ] Purchase Return (with journal entry)
- [ ] Receipt Voucher
- [ ] Payment Voucher
- [ ] Contra Voucher
- [ ] Journal Voucher

### Phase 7: Reports
- [ ] Trial Balance
- [ ] Profit & Loss
- [ ] Balance Sheet
- [ ] Ledger Report
- [ ] Customer Outstanding
- [ ] Vendor Outstanding
- [ ] Aging Report
- [ ] Day Book
- [ ] Cash/Bank Book

### Phase 8: Frontend
- [ ] Setup routing
- [ ] Create layout components
- [ ] Create common UI components
- [ ] Login/Register pages
- [ ] Dashboard page
- [ ] Customer list & form
- [ ] Vendor list & form
- [ ] Product list & form
- [ ] COA tree view
- [ ] Sales Invoice form
- [ ] Purchase Invoice form
- [ ] Receipt/Payment forms
- [ ] All report pages

### Phase 9: Testing
- [ ] Backend unit tests
- [ ] Backend integration tests
- [ ] Frontend component tests
- [ ] E2E tests

### Phase 10: Deployment
- [ ] Docker build & test
- [ ] CI/CD pipeline
- [ ] Production deployment
- [ ] Monitoring setup

---

## Priority Order

### Critical (Week 1-2)
1. Project setup
2. Database schema
3. Authentication
4. Chart of Accounts
5. Ledgers
6. Customers (with auto-ledger)
7. Vendors (with auto-ledger)
8. Journal Entry Engine

### High Priority (Week 3-4)
1. Sales Invoice
2. Purchase Invoice
3. Receipt Voucher
4. Payment Voucher
5. Trial Balance
6. Basic Frontend (Login, Dashboard)

### Medium Priority (Week 5-6)
1. All other vouchers
2. P&L and Balance Sheet
3. Ledger reports
4. Outstanding reports
5. Complete Frontend

### Low Priority (Week 7+)
1. Inventory management
2. Orders (Sales/Purchase)
3. Aging reports
4. PDF generation
5. Email notifications
6. Dashboard analytics

---

## Success Criteria

| Metric | Target |
|--------|--------|
| Trial Balance | Always Balanced (Dr = Cr) |
| Journal Entries | 100% Double-Entry Compliant |
| Ledger Balances | Calculated from journal_lines |
| API Response | < 200ms average |
| Test Coverage | > 80% |

---

*Follow this task master step by step to build a production-grade Professional Bookkeeper Accounting System.*
