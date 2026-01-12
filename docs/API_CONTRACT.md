# API Contract Documentation

## Professional Bookkeeper Accounting System - RESTful API

---

## Table of Contents

1. [API Overview](#api-overview)
2. [Authentication](#authentication)
3. [Common Response Formats](#common-response-formats)
4. [Modules](#modules)
   - [Auth Module](#auth-module)
   - [Company Module](#company-module)
   - [Chart of Accounts Module](#chart-of-accounts-module)
   - [Ledger Module](#ledger-module)
   - [Customer Module](#customer-module)
   - [Vendor Module](#vendor-module)
   - [Product Module](#product-module)
   - [Voucher Module](#voucher-module)
   - [Sales Invoice Module](#sales-invoice-module)
   - [Purchase Invoice Module](#purchase-invoice-module)
   - [Receipt Module](#receipt-module)
   - [Payment Module](#payment-module)
   - [Journal Module](#journal-module)
   - [Reports Module](#reports-module)
5. [Error Codes](#error-codes)
6. [Rate Limiting](#rate-limiting)

---

## API Overview

### Base URL
```
Production: https://api.yourdomain.com/api/v1
Development: http://localhost:3000/api/v1
```

### Headers
```
Content-Type: application/json
Authorization: Bearer <jwt_token>
X-Company-ID: <company_id>
```

### HTTP Methods
| Method | Description |
|--------|-------------|
| GET | Retrieve resource(s) |
| POST | Create new resource |
| PUT | Update entire resource |
| PATCH | Partial update |
| DELETE | Delete resource |

---

## Authentication

### Register
```http
POST /auth/register
```

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securePassword123",
  "phone": "+919876543210",
  "company_name": "ABC Corporation",
  "company_email": "info@abc.com"
}
```

**Response: 201 Created**
```json
{
  "success": true,
  "message": "Registration successful",
  "data": {
    "user": {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "role": "ADMIN"
    },
    "company": {
      "id": 1,
      "company_name": "ABC Corporation"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

---

### Login
```http
POST /auth/login
```

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "securePassword123"
}
```

**Response: 200 OK**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "role": "ADMIN",
      "companies": [
        {
          "id": 1,
          "company_name": "ABC Corporation",
          "is_default": true
        }
      ]
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_in": 86400
  }
}
```

---

### Refresh Token
```http
POST /auth/refresh-token
```

**Request Body:**
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

### Logout
```http
POST /auth/logout
```

---

### Get Current User
```http
GET /auth/me
```

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "role": "ADMIN",
    "current_company": {
      "id": 1,
      "company_name": "ABC Corporation"
    }
  }
}
```

---

## Common Response Formats

### Success Response
```json
{
  "success": true,
  "message": "Operation successful",
  "data": { ... }
}
```

### Paginated Response
```json
{
  "success": true,
  "data": {
    "items": [ ... ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150,
      "total_pages": 8,
      "has_next": true,
      "has_prev": false
    }
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Email is required"
      }
    ]
  }
}
```

---

## Modules

---

## Company Module

### Get Company Details
```http
GET /companies/:id
```

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "company_name": "ABC Corporation",
    "company_code": "ABC001",
    "email": "info@abc.com",
    "phone": "+919876543210",
    "address": "123 Business Street",
    "city": "Mumbai",
    "state": "Maharashtra",
    "country": "India",
    "pincode": "400001",
    "gstin": "27AAAAA0000A1Z5",
    "pan_number": "AAAAA0000A",
    "currency": "INR",
    "financial_year_start": 4,
    "created_at": "2024-01-01T00:00:00.000Z"
  }
}
```

---

### Update Company
```http
PUT /companies/:id
```

**Request Body:**
```json
{
  "company_name": "ABC Corporation Pvt Ltd",
  "email": "contact@abc.com",
  "phone": "+919876543210",
  "address": "456 New Business Street",
  "city": "Mumbai",
  "state": "Maharashtra",
  "gstin": "27AAAAA0000A1Z5"
}
```

---

## Chart of Accounts Module

### List All Accounts
```http
GET /coa
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| account_type | string | Filter by type (Assets, Liabilities, etc.) |
| is_group | boolean | Filter groups only |
| is_active | boolean | Filter active accounts |
| parent_id | integer | Filter by parent |
| search | string | Search by name/code |

**Response: 200 OK**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "account_code": "1000",
      "account_name": "Assets",
      "account_type": "Assets",
      "account_category": "CurrentAssets",
      "parent_id": null,
      "is_group": true,
      "is_control_account": false,
      "level": 0,
      "is_active": true,
      "children": [
        {
          "id": 2,
          "account_code": "1100",
          "account_name": "Current Assets",
          "account_type": "Assets",
          "parent_id": 1,
          "is_group": true,
          "level": 1,
          "children": [
            {
              "id": 3,
              "account_code": "1200",
              "account_name": "Accounts Receivable",
              "is_control_account": true,
              "level": 2,
              "children": []
            }
          ]
        }
      ]
    }
  ]
}
```

---

### Get Account Hierarchy (Tree View)
```http
GET /coa/tree
```

---

### Create Account
```http
POST /coa
```

**Request Body:**
```json
{
  "account_code": "1310",
  "account_name": "Prepaid Expenses",
  "account_type": "Assets",
  "account_category": "CurrentAssets",
  "parent_id": 2,
  "is_group": false,
  "description": "Prepaid expenses account"
}
```

**Response: 201 Created**
```json
{
  "success": true,
  "message": "Account created successfully",
  "data": {
    "id": 15,
    "account_code": "1310",
    "account_name": "Prepaid Expenses",
    "account_type": "Assets",
    "parent_id": 2,
    "is_group": false,
    "level": 2,
    "created_at": "2024-01-15T10:30:00.000Z"
  }
}
```

---

### Update Account
```http
PUT /coa/:id
```

---

### Delete Account
```http
DELETE /coa/:id
```

**Note:** Cannot delete if ledgers or child accounts exist.

---

## Ledger Module

### List All Ledgers
```http
GET /ledgers
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| ledger_type | string | Customer, Vendor, Bank, Cash, etc. |
| account_id | integer | Filter by COA account |
| entity_type | string | Customer, Vendor, Bank |
| is_active | boolean | Filter active ledgers |
| search | string | Search by name/code |
| page | integer | Page number |
| limit | integer | Items per page |

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": 1,
        "ledger_code": "CUST-001",
        "ledger_name": "ABC Trading Co",
        "ledger_type": "Customer",
        "account_id": 3,
        "account_name": "Accounts Receivable",
        "entity_type": "Customer",
        "entity_id": 1,
        "opening_balance": 5000.00,
        "opening_balance_type": "Debit",
        "current_balance": 15000.00,
        "current_balance_type": "Debit",
        "is_active": true
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 50
    }
  }
}
```

---

### Get Ledger with Balance
```http
GET /ledgers/:id
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| as_on_date | date | Balance as on date |

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "ledger_code": "CUST-001",
    "ledger_name": "ABC Trading Co",
    "ledger_type": "Customer",
    "account": {
      "id": 3,
      "account_code": "1200",
      "account_name": "Accounts Receivable"
    },
    "entity": {
      "type": "Customer",
      "id": 1,
      "name": "ABC Trading Co",
      "phone": "+919876543210"
    },
    "opening_balance": 5000.00,
    "opening_balance_type": "Debit",
    "balance": {
      "total_debit": 50000.00,
      "total_credit": 40000.00,
      "closing_balance": 15000.00,
      "closing_balance_type": "Debit"
    }
  }
}
```

---

### Get Ledger Report (Statement)
```http
GET /ledgers/:id/report
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| from_date | date | Start date |
| to_date | date | End date |

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "ledger": {
      "id": 1,
      "ledger_name": "ABC Trading Co"
    },
    "period": {
      "from_date": "2024-01-01",
      "to_date": "2024-01-31"
    },
    "opening_balance": 5000.00,
    "opening_balance_type": "Debit",
    "entries": [
      {
        "date": "2024-01-05",
        "voucher_number": "SI-2024-0001",
        "voucher_type": "SalesInvoice",
        "narration": "Sales Invoice to ABC Trading",
        "debit": 11800.00,
        "credit": 0.00,
        "balance": 16800.00,
        "balance_type": "Dr"
      },
      {
        "date": "2024-01-15",
        "voucher_number": "RV-2024-0001",
        "voucher_type": "Receipt",
        "narration": "Receipt from ABC Trading",
        "debit": 0.00,
        "credit": 11800.00,
        "balance": 5000.00,
        "balance_type": "Dr"
      }
    ],
    "closing_balance": 5000.00,
    "closing_balance_type": "Debit",
    "summary": {
      "total_debit": 11800.00,
      "total_credit": 11800.00
    }
  }
}
```

---

## Customer Module

### List Customers
```http
GET /customers
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| search | string | Search by name/code/phone |
| is_active | boolean | Filter active customers |
| has_outstanding | boolean | Filter with outstanding |
| page | integer | Page number |
| limit | integer | Items per page |

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": 1,
        "customer_code": "CUST-001",
        "customer_name": "ABC Trading Co",
        "company_name": "ABC Trading Co Pvt Ltd",
        "phone": "+919876543210",
        "email": "info@abctrading.com",
        "city": "Mumbai",
        "gstin": "27AAAAA0000A1Z5",
        "credit_limit": 100000.00,
        "ledger_id": 10,
        "outstanding_balance": 15000.00,
        "is_active": true
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 100
    }
  }
}
```

---

### Get Customer Detail
```http
GET /customers/:id
```

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "customer_code": "CUST-001",
    "customer_name": "ABC Trading Co",
    "customer_name_arabic": "",
    "company_name": "ABC Trading Co Pvt Ltd",
    "phone": "+919876543210",
    "mobile": "+919876543211",
    "email": "info@abctrading.com",
    "website": "www.abctrading.com",
    "billing_address": "123 Main Street",
    "shipping_address": "456 Warehouse Road",
    "city": "Mumbai",
    "state": "Maharashtra",
    "country": "India",
    "pincode": "400001",
    "state_code": "27",
    "credit_limit": 100000.00,
    "credit_period_days": 30,
    "bank_name": "HDFC Bank",
    "bank_branch": "Fort",
    "bank_account_number": "1234567890",
    "bank_ifsc": "HDFC0000001",
    "enable_gst": true,
    "gstin": "27AAAAA0000A1Z5",
    "pan_number": "AAAAA0000A",
    "ledger": {
      "id": 10,
      "ledger_code": "CUST-001",
      "opening_balance": 5000.00,
      "current_balance": 15000.00,
      "balance_type": "Debit"
    },
    "is_active": true,
    "created_at": "2024-01-01T00:00:00.000Z"
  }
}
```

---

### Create Customer
```http
POST /customers
```

**Request Body:**
```json
{
  "customer_code": "CUST-002",
  "customer_name": "XYZ Industries",
  "company_name": "XYZ Industries Pvt Ltd",
  "phone": "+919876543220",
  "email": "contact@xyz.com",
  "billing_address": "789 Industrial Area",
  "city": "Delhi",
  "state": "Delhi",
  "country": "India",
  "pincode": "110001",
  "credit_limit": 50000.00,
  "credit_period_days": 15,
  "enable_gst": true,
  "gstin": "07BBBBB0000B1Z5",
  "opening_balance": 10000.00,
  "opening_balance_type": "Debit"
}
```

**Response: 201 Created**
```json
{
  "success": true,
  "message": "Customer created successfully",
  "data": {
    "id": 2,
    "customer_code": "CUST-002",
    "customer_name": "XYZ Industries",
    "ledger_id": 11,
    "ledger": {
      "id": 11,
      "ledger_code": "CUST-002",
      "ledger_name": "XYZ Industries",
      "opening_balance": 10000.00
    }
  }
}
```

**Note:** Ledger is automatically created under Accounts Receivable control account.

---

### Update Customer
```http
PUT /customers/:id
```

---

### Delete Customer (Soft Delete)
```http
DELETE /customers/:id
```

**Note:** Cannot delete if ledger has journal entries. Will set `is_active = false` instead.

---

### Get Customer Outstanding
```http
GET /customers/:id/outstanding
```

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "customer": {
      "id": 1,
      "customer_name": "ABC Trading Co"
    },
    "outstanding": {
      "total_outstanding": 15000.00,
      "overdue_amount": 5000.00
    },
    "invoices": [
      {
        "invoice_number": "SI-2024-0001",
        "invoice_date": "2024-01-05",
        "due_date": "2024-02-04",
        "total_amount": 11800.00,
        "paid_amount": 0.00,
        "balance_due": 11800.00,
        "days_overdue": 10,
        "status": "Overdue"
      }
    ]
  }
}
```

---

### Get Customer Ledger Report
```http
GET /customers/:id/ledger
```

Same as `/ledgers/:id/report`

---

## Vendor Module

### List Vendors
```http
GET /vendors
```

**Query Parameters:**
Same as customers

---

### Get Vendor Detail
```http
GET /vendors/:id
```

---

### Create Vendor
```http
POST /vendors
```

**Request Body:**
```json
{
  "vendor_code": "VEND-001",
  "vendor_name": "Raw Materials Supplier",
  "company_name": "RM Suppliers Pvt Ltd",
  "phone": "+919876543230",
  "email": "sales@rmsuppliers.com",
  "billing_address": "Industrial Zone",
  "city": "Chennai",
  "state": "Tamil Nadu",
  "country": "India",
  "pincode": "600001",
  "credit_period_days": 30,
  "enable_gst": true,
  "gstin": "33CCCCC0000C1Z5",
  "opening_balance": 5000.00,
  "opening_balance_type": "Credit"
}
```

**Note:** Ledger is automatically created under Accounts Payable control account.

---

### Update Vendor
```http
PUT /vendors/:id
```

---

### Delete Vendor (Soft Delete)
```http
DELETE /vendors/:id
```

---

### Get Vendor Outstanding
```http
GET /vendors/:id/outstanding
```

---

## Product Module

### List Products
```http
GET /products
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| search | string | Search by name/code/sku |
| category_id | integer | Filter by category |
| is_active | boolean | Filter active products |
| low_stock | boolean | Filter low stock items |
| page | integer | Page number |
| limit | integer | Items per page |

---

### Get Product Detail
```http
GET /products/:id
```

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "product_code": "PROD-001",
    "product_name": "Widget A",
    "description": "High quality widget",
    "hsn_code": "8471",
    "sku": "WA-001",
    "barcode": "1234567890123",
    "category": {
      "id": 1,
      "category_name": "Widgets"
    },
    "unit": {
      "id": 1,
      "unit_name": "Pieces",
      "unit_symbol": "pcs"
    },
    "purchase_price": 80.00,
    "sale_price": 100.00,
    "mrp": 120.00,
    "tax_rate": 18.00,
    "opening_stock": 100,
    "current_stock": 75,
    "min_stock_level": 20,
    "reorder_level": 30,
    "stock_by_warehouse": [
      {
        "warehouse_id": 1,
        "warehouse_name": "Main Warehouse",
        "quantity": 50
      },
      {
        "warehouse_id": 2,
        "warehouse_name": "Branch Warehouse",
        "quantity": 25
      }
    ],
    "is_active": true
  }
}
```

---

### Create Product
```http
POST /products
```

**Request Body:**
```json
{
  "product_code": "PROD-002",
  "product_name": "Widget B",
  "description": "Premium widget",
  "hsn_code": "8471",
  "sku": "WB-001",
  "category_id": 1,
  "unit_id": 1,
  "purchase_price": 150.00,
  "sale_price": 200.00,
  "mrp": 250.00,
  "tax_rate": 18.00,
  "opening_stock": 50,
  "min_stock_level": 10,
  "reorder_level": 20
}
```

---

### Update Product
```http
PUT /products/:id
```

---

### Get Product Stock
```http
GET /products/:id/stock
```

---

## Voucher Module

### List Vouchers
```http
GET /vouchers
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| voucher_type | string | SalesInvoice, PurchaseInvoice, Receipt, etc. |
| status | string | Draft, Posted, Cancelled |
| from_date | date | From date |
| to_date | date | To date |
| party_ledger_id | integer | Filter by party |
| page | integer | Page number |
| limit | integer | Items per page |

---

### Get Voucher Detail
```http
GET /vouchers/:id
```

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "voucher_type": "SalesInvoice",
    "voucher_number": "SI-2024-0001",
    "voucher_date": "2024-01-15",
    "party_ledger": {
      "id": 10,
      "ledger_name": "ABC Trading Co"
    },
    "subtotal": 10000.00,
    "tax_amount": 1800.00,
    "discount_amount": 0.00,
    "total_amount": 11800.00,
    "narration": "Sales to ABC Trading",
    "status": "Posted",
    "journal_entry": {
      "id": 1,
      "entry_number": "JE-2024-0001",
      "lines": [
        {
          "ledger_name": "ABC Trading Co",
          "debit": 11800.00,
          "credit": 0.00
        },
        {
          "ledger_name": "Sales Income",
          "debit": 0.00,
          "credit": 10000.00
        },
        {
          "ledger_name": "GST Output",
          "debit": 0.00,
          "credit": 1800.00
        }
      ]
    },
    "voucher_lines": [
      {
        "product_name": "Widget A",
        "quantity": 100,
        "rate": 100.00,
        "amount": 10000.00,
        "tax_rate": 18.00,
        "tax_amount": 1800.00
      }
    ],
    "created_at": "2024-01-15T10:00:00.000Z"
  }
}
```

---

## Sales Invoice Module

### List Sales Invoices
```http
GET /sales-invoices
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| customer_id | integer | Filter by customer |
| status | string | Active, Cancelled |
| payment_status | string | Unpaid, PartiallyPaid, Paid |
| from_date | date | From date |
| to_date | date | To date |
| page | integer | Page number |
| limit | integer | Items per page |

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": 1,
        "invoice_number": "SI-2024-0001",
        "invoice_date": "2024-01-15",
        "due_date": "2024-02-14",
        "customer": {
          "id": 1,
          "customer_name": "ABC Trading Co"
        },
        "subtotal": 10000.00,
        "tax_amount": 1800.00,
        "total_amount": 11800.00,
        "paid_amount": 0.00,
        "balance_due": 11800.00,
        "payment_status": "Unpaid",
        "status": "Active"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 50
    }
  }
}
```

---

### Get Sales Invoice Detail
```http
GET /sales-invoices/:id
```

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "invoice_number": "SI-2024-0001",
    "manual_invoice_no": "INV-001",
    "invoice_date": "2024-01-15",
    "due_date": "2024-02-14",
    "customer": {
      "id": 1,
      "customer_code": "CUST-001",
      "customer_name": "ABC Trading Co",
      "billing_address": "123 Main Street, Mumbai",
      "gstin": "27AAAAA0000A1Z5"
    },
    "sales_order": {
      "id": 1,
      "order_number": "SO-2024-0001"
    },
    "items": [
      {
        "id": 1,
        "line_number": 1,
        "product": {
          "id": 1,
          "product_code": "PROD-001",
          "product_name": "Widget A"
        },
        "warehouse": {
          "id": 1,
          "warehouse_name": "Main Warehouse"
        },
        "hsn_code": "8471",
        "quantity": 100,
        "rate": 100.00,
        "amount": 10000.00,
        "tax_rate": 18.00,
        "tax_amount": 1800.00,
        "discount_amount": 0.00
      }
    ],
    "subtotal": 10000.00,
    "tax_amount": 1800.00,
    "discount_amount": 0.00,
    "total_amount": 11800.00,
    "paid_amount": 0.00,
    "balance_due": 11800.00,
    "payment_status": "Unpaid",
    "notes": "Thank you for your business",
    "terms": "Payment due within 30 days",
    "voucher_id": 1,
    "journal_entry_id": 1,
    "status": "Active",
    "created_at": "2024-01-15T10:00:00.000Z"
  }
}
```

---

### Create Sales Invoice
```http
POST /sales-invoices
```

**Request Body:**
```json
{
  "customer_id": 1,
  "invoice_date": "2024-01-15",
  "due_date": "2024-02-14",
  "order_id": 1,
  "items": [
    {
      "product_id": 1,
      "warehouse_id": 1,
      "quantity": 100,
      "rate": 100.00,
      "tax_rate": 18.00,
      "discount_amount": 0.00
    },
    {
      "product_id": 2,
      "warehouse_id": 1,
      "quantity": 50,
      "rate": 200.00,
      "tax_rate": 18.00,
      "discount_amount": 500.00
    }
  ],
  "notes": "Thank you for your business",
  "terms": "Payment due within 30 days"
}
```

**Response: 201 Created**
```json
{
  "success": true,
  "message": "Sales invoice created successfully",
  "data": {
    "id": 2,
    "invoice_number": "SI-2024-0002",
    "customer_name": "ABC Trading Co",
    "total_amount": 23100.00,
    "voucher_id": 2,
    "journal_entry": {
      "id": 2,
      "entry_number": "JE-2024-0002",
      "total_debit": 23100.00,
      "total_credit": 23100.00,
      "lines": [
        {
          "ledger": "ABC Trading Co",
          "debit": 23100.00,
          "credit": 0.00
        },
        {
          "ledger": "Sales Income",
          "debit": 0.00,
          "credit": 19593.22
        },
        {
          "ledger": "GST Output",
          "debit": 0.00,
          "credit": 3506.78
        }
      ]
    }
  }
}
```

---

### Update Sales Invoice
```http
PUT /sales-invoices/:id
```

**Note:** Can only update if no payments received. Will reverse and recreate journal entry.

---

### Cancel Sales Invoice
```http
POST /sales-invoices/:id/cancel
```

**Request Body:**
```json
{
  "reason": "Customer cancelled order"
}
```

**Note:** Creates reversal journal entry.

---

### Get Invoice PDF
```http
GET /sales-invoices/:id/pdf
```

**Response:** PDF file download

---

## Purchase Invoice Module

### List Purchase Invoices
```http
GET /purchase-invoices
```

---

### Create Purchase Invoice
```http
POST /purchase-invoices
```

**Request Body:**
```json
{
  "vendor_id": 1,
  "invoice_number": "PINV-001",
  "invoice_date": "2024-01-10",
  "due_date": "2024-02-09",
  "items": [
    {
      "product_id": 1,
      "warehouse_id": 1,
      "quantity": 200,
      "rate": 80.00,
      "tax_rate": 18.00
    }
  ],
  "notes": "Raw material purchase"
}
```

**Journal Entry Created:**
```
Dr  Purchase Expense     ₹16,000.00
Dr  GST Input             ₹2,880.00
Cr  Vendor Ledger                    ₹18,880.00
```

---

## Receipt Module

### List Receipts
```http
GET /receipts
```

---

### Create Receipt (Customer Payment)
```http
POST /receipts
```

**Request Body:**
```json
{
  "customer_id": 1,
  "receipt_date": "2024-01-20",
  "cash_bank_ledger_id": 5,
  "amount": 11800.00,
  "payment_mode": "BankTransfer",
  "reference_number": "UTR123456",
  "allocations": [
    {
      "invoice_id": 1,
      "amount": 11800.00
    }
  ],
  "narration": "Payment received from ABC Trading"
}
```

**Response: 201 Created**
```json
{
  "success": true,
  "message": "Receipt created successfully",
  "data": {
    "id": 1,
    "voucher_number": "RV-2024-0001",
    "receipt_date": "2024-01-20",
    "customer_name": "ABC Trading Co",
    "amount": 11800.00,
    "journal_entry": {
      "id": 3,
      "entry_number": "JE-2024-0003",
      "lines": [
        {
          "ledger": "HDFC Bank",
          "debit": 11800.00,
          "credit": 0.00
        },
        {
          "ledger": "ABC Trading Co",
          "debit": 0.00,
          "credit": 11800.00
        }
      ]
    }
  }
}
```

---

## Payment Module

### List Payments
```http
GET /payments
```

---

### Create Payment (Vendor Payment)
```http
POST /payments
```

**Request Body:**
```json
{
  "vendor_id": 1,
  "payment_date": "2024-01-25",
  "cash_bank_ledger_id": 5,
  "amount": 18880.00,
  "payment_mode": "BankTransfer",
  "reference_number": "UTR789012",
  "allocations": [
    {
      "invoice_id": 1,
      "amount": 18880.00
    }
  ],
  "narration": "Payment to Raw Materials Supplier"
}
```

**Journal Entry Created:**
```
Dr  Vendor Ledger        ₹18,880.00
Cr  HDFC Bank                        ₹18,880.00
```

---

## Journal Module

### List Journal Entries
```http
GET /journal-entries
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| voucher_type | string | Filter by voucher type |
| status | string | Draft, Posted, Reversed |
| from_date | date | From date |
| to_date | date | To date |
| ledger_id | integer | Filter by ledger |
| page | integer | Page number |
| limit | integer | Items per page |

---

### Get Journal Entry Detail
```http
GET /journal-entries/:id
```

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "entry_number": "JE-2024-0001",
    "voucher_type": "SalesInvoice",
    "voucher_number": "SI-2024-0001",
    "entry_date": "2024-01-15",
    "narration": "Sales Invoice to ABC Trading",
    "total_debit": 11800.00,
    "total_credit": 11800.00,
    "status": "Posted",
    "is_opening_entry": false,
    "is_reversal": false,
    "lines": [
      {
        "id": 1,
        "line_number": 1,
        "ledger": {
          "id": 10,
          "ledger_code": "CUST-001",
          "ledger_name": "ABC Trading Co"
        },
        "description": "Invoice SI-2024-0001",
        "debit_amount": 11800.00,
        "credit_amount": 0.00
      },
      {
        "id": 2,
        "line_number": 2,
        "ledger": {
          "id": 20,
          "ledger_code": "SALES",
          "ledger_name": "Sales Income"
        },
        "description": "Invoice SI-2024-0001",
        "debit_amount": 0.00,
        "credit_amount": 10000.00
      },
      {
        "id": 3,
        "line_number": 3,
        "ledger": {
          "id": 21,
          "ledger_code": "GST-OUT",
          "ledger_name": "GST Output"
        },
        "description": "GST on SI-2024-0001",
        "debit_amount": 0.00,
        "credit_amount": 1800.00
      }
    ],
    "created_by": {
      "id": 1,
      "name": "John Doe"
    },
    "created_at": "2024-01-15T10:00:00.000Z"
  }
}
```

---

### Create Journal Entry (Manual)
```http
POST /journal-entries
```

**Request Body:**
```json
{
  "entry_date": "2024-01-31",
  "narration": "Depreciation entry for January 2024",
  "lines": [
    {
      "ledger_id": 30,
      "description": "Depreciation on Furniture",
      "debit_amount": 5000.00,
      "credit_amount": 0.00
    },
    {
      "ledger_id": 31,
      "description": "Accumulated Depreciation",
      "debit_amount": 0.00,
      "credit_amount": 5000.00
    }
  ]
}
```

**Response: 201 Created**
```json
{
  "success": true,
  "message": "Journal entry created successfully",
  "data": {
    "id": 10,
    "entry_number": "JE-2024-0010",
    "voucher_type": "Journal",
    "voucher_number": "JV-2024-0001",
    "entry_date": "2024-01-31",
    "total_debit": 5000.00,
    "total_credit": 5000.00,
    "status": "Posted"
  }
}
```

---

### Reverse Journal Entry
```http
POST /journal-entries/:id/reverse
```

**Request Body:**
```json
{
  "reason": "Entry made in error",
  "reversal_date": "2024-01-31"
}
```

**Response: 200 OK**
```json
{
  "success": true,
  "message": "Journal entry reversed successfully",
  "data": {
    "original_entry": {
      "id": 1,
      "entry_number": "JE-2024-0001",
      "status": "Reversed"
    },
    "reversal_entry": {
      "id": 11,
      "entry_number": "JE-2024-0011",
      "voucher_number": "REV-SI-2024-0001",
      "is_reversal": true,
      "reversed_entry_id": 1
    }
  }
}
```

---

## Reports Module

### Trial Balance
```http
GET /reports/trial-balance
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| as_on_date | date | Balance as on date |
| show_zero_balance | boolean | Include zero balance ledgers |

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "report_date": "2024-01-31",
    "company": {
      "name": "ABC Corporation"
    },
    "ledgers": [
      {
        "ledger_id": 1,
        "ledger_code": "1110",
        "ledger_name": "Cash",
        "ledger_type": "Cash",
        "debit": 50000.00,
        "credit": 0.00
      },
      {
        "ledger_id": 2,
        "ledger_code": "1121",
        "ledger_name": "HDFC Bank",
        "ledger_type": "Bank",
        "debit": 150000.00,
        "credit": 0.00
      },
      {
        "ledger_id": 10,
        "ledger_code": "CUST-001",
        "ledger_name": "ABC Trading Co",
        "ledger_type": "Customer",
        "debit": 15000.00,
        "credit": 0.00
      },
      {
        "ledger_id": 20,
        "ledger_code": "SALES",
        "ledger_name": "Sales Income",
        "ledger_type": "Income",
        "debit": 0.00,
        "credit": 200000.00
      }
    ],
    "totals": {
      "total_debit": 500000.00,
      "total_credit": 500000.00,
      "difference": 0.00,
      "is_balanced": true
    }
  }
}
```

---

### Profit & Loss
```http
GET /reports/profit-loss
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| from_date | date | Period start date |
| to_date | date | Period end date |

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "period": {
      "from_date": "2024-01-01",
      "to_date": "2024-01-31"
    },
    "income": {
      "items": [
        {
          "account_code": "4100",
          "account_name": "Sales Income",
          "amount": 200000.00
        },
        {
          "account_code": "4200",
          "account_name": "Sales Return",
          "amount": -5000.00
        },
        {
          "account_code": "4300",
          "account_name": "Other Income",
          "amount": 2000.00
        }
      ],
      "total": 197000.00
    },
    "expenses": {
      "items": [
        {
          "account_code": "5110",
          "account_name": "Purchase Expense",
          "amount": 100000.00
        },
        {
          "account_code": "5120",
          "account_name": "Purchase Return",
          "amount": -3000.00
        },
        {
          "account_code": "5210",
          "account_name": "Rent Expense",
          "amount": 15000.00
        },
        {
          "account_code": "5220",
          "account_name": "Salary Expense",
          "amount": 40000.00
        }
      ],
      "total": 152000.00
    },
    "net_profit": 45000.00,
    "net_profit_type": "Profit"
  }
}
```

---

### Balance Sheet
```http
GET /reports/balance-sheet
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| as_on_date | date | Balance as on date |

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "as_on_date": "2024-01-31",
    "assets": {
      "current_assets": {
        "items": [
          { "name": "Cash", "amount": 50000.00 },
          { "name": "Bank Accounts", "amount": 150000.00 },
          { "name": "Accounts Receivable", "amount": 75000.00 },
          { "name": "Inventory", "amount": 100000.00 }
        ],
        "total": 375000.00
      },
      "fixed_assets": {
        "items": [
          { "name": "Furniture & Fixtures", "amount": 50000.00 },
          { "name": "Computer Equipment", "amount": 30000.00 }
        ],
        "total": 80000.00
      },
      "total_assets": 455000.00
    },
    "liabilities": {
      "current_liabilities": {
        "items": [
          { "name": "Accounts Payable", "amount": 60000.00 },
          { "name": "GST Payable", "amount": 15000.00 }
        ],
        "total": 75000.00
      },
      "long_term_liabilities": {
        "items": [],
        "total": 0.00
      },
      "total_liabilities": 75000.00
    },
    "equity": {
      "items": [
        { "name": "Share Capital", "amount": 300000.00 },
        { "name": "Retained Earnings", "amount": 35000.00 },
        { "name": "Current Year Profit", "amount": 45000.00 }
      ],
      "total_equity": 380000.00
    },
    "total_liabilities_and_equity": 455000.00,
    "is_balanced": true
  }
}
```

---

### Customer Outstanding Report
```http
GET /reports/customer-outstanding
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| as_on_date | date | Balance as on date |
| min_amount | decimal | Minimum outstanding amount |

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "as_on_date": "2024-01-31",
    "customers": [
      {
        "customer_id": 1,
        "customer_code": "CUST-001",
        "customer_name": "ABC Trading Co",
        "opening_balance": 5000.00,
        "invoiced": 50000.00,
        "received": 40000.00,
        "outstanding": 15000.00,
        "overdue": 5000.00
      },
      {
        "customer_id": 2,
        "customer_code": "CUST-002",
        "customer_name": "XYZ Industries",
        "opening_balance": 10000.00,
        "invoiced": 80000.00,
        "received": 30000.00,
        "outstanding": 60000.00,
        "overdue": 20000.00
      }
    ],
    "totals": {
      "total_outstanding": 75000.00,
      "total_overdue": 25000.00
    }
  }
}
```

---

### Vendor Outstanding Report
```http
GET /reports/vendor-outstanding
```

---

### Aging Report
```http
GET /reports/aging
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| type | string | customer or vendor |
| as_on_date | date | Balance as on date |

**Response: 200 OK**
```json
{
  "success": true,
  "data": {
    "type": "customer",
    "as_on_date": "2024-01-31",
    "aging_buckets": ["Current", "1-30 Days", "31-60 Days", "61-90 Days", "90+ Days"],
    "parties": [
      {
        "party_id": 1,
        "party_name": "ABC Trading Co",
        "current": 10000.00,
        "days_1_30": 3000.00,
        "days_31_60": 2000.00,
        "days_61_90": 0.00,
        "days_90_plus": 0.00,
        "total": 15000.00
      }
    ],
    "totals": {
      "current": 50000.00,
      "days_1_30": 15000.00,
      "days_31_60": 8000.00,
      "days_61_90": 2000.00,
      "days_90_plus": 0.00,
      "total": 75000.00
    }
  }
}
```

---

### Day Book
```http
GET /reports/day-book
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| date | date | Date for day book |
| voucher_type | string | Filter by voucher type |

---

### Cash/Bank Book
```http
GET /reports/cash-bank-book
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| ledger_id | integer | Cash or Bank ledger ID |
| from_date | date | Start date |
| to_date | date | End date |

---

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| VALIDATION_ERROR | 400 | Invalid input data |
| UNAUTHORIZED | 401 | Authentication required |
| FORBIDDEN | 403 | Insufficient permissions |
| NOT_FOUND | 404 | Resource not found |
| CONFLICT | 409 | Resource conflict (duplicate) |
| ACCOUNTING_ERROR | 422 | Accounting rule violation |
| INTERNAL_ERROR | 500 | Server error |

### Accounting-Specific Errors

| Code | Description |
|------|-------------|
| JOURNAL_UNBALANCED | Debit and Credit totals don't match |
| LEDGER_HAS_ENTRIES | Cannot delete ledger with journal entries |
| CUSTOMER_HAS_TRANSACTIONS | Cannot delete customer with transactions |
| VOUCHER_ALREADY_POSTED | Voucher is already posted |
| VOUCHER_ALREADY_REVERSED | Voucher is already reversed |
| FISCAL_YEAR_CLOSED | Cannot post to closed fiscal year |
| INSUFFICIENT_STOCK | Not enough stock for sale |
| CONTRA_INVALID_LEDGER | Contra voucher can only use Cash/Bank ledgers |

---

## Rate Limiting

| Endpoint Type | Limit |
|---------------|-------|
| Authentication | 10 requests/minute |
| Read Operations | 100 requests/minute |
| Write Operations | 30 requests/minute |
| Reports | 20 requests/minute |
| PDF Generation | 10 requests/minute |

**Rate Limit Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1609459200
```

---

## Webhook Events (Future)

| Event | Description |
|-------|-------------|
| invoice.created | New invoice created |
| invoice.paid | Invoice fully paid |
| payment.received | Payment received |
| payment.made | Payment made to vendor |
| stock.low | Stock below reorder level |

---

*This API contract provides the complete interface for the Professional Bookkeeper Accounting System.*
