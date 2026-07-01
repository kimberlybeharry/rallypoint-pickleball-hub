# Business Requirements Specification

**Document ID:** BRS-001  
**Project:** SafeArmor TT Enterprise Retail Platform (SafeArmor ERP)  
**Version:** 1.0  
**Status:** Draft  
**Date:** 2026-07-01  
**Prepared by:** Engineering Organization  

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Business Context](#2-business-context)
3. [Business Objectives](#3-business-objectives)
4. [Stakeholders](#4-stakeholders)
5. [Current State Analysis](#5-current-state-analysis)
6. [Future State Vision](#6-future-state-vision)
7. [Business Requirements](#7-business-requirements)
8. [Business Rules](#8-business-rules)
9. [Constraints](#9-constraints)
10. [Assumptions](#10-assumptions)
11. [Dependencies](#11-dependencies)
12. [Success Criteria](#12-success-criteria)
13. [Risks](#13-risks)
14. [Glossary](#14-glossary)

---

## 1. Executive Summary

SafeArmor TT is a retail company based in Trinidad and Tobago specialising in medical scrubs, medical accessories, uniforms, and healthcare products. The company requires an enterprise-grade retail management platform to unify all aspects of its operations — from point of sale and inventory management to e-commerce, customer relationship management, accounting, and business intelligence.

This document defines the complete set of business requirements that the SafeArmor ERP must satisfy. The system must be designed generically enough to support any retail business and must accommodate future multi-store, multi-warehouse, multi-company, and multi-country expansion without requiring a database redesign.

---

## 2. Business Context

### 2.1 Company Profile

| Attribute | Detail |
|-----------|--------|
| Company Name | SafeArmor TT |
| Industry | Healthcare Retail |
| Geography | Trinidad and Tobago (primary) |
| Business Model | B2C Retail (physical store + e-commerce) |
| Current Scale | 1 physical store |
| Currency | Trinidad and Tobago Dollar (TTD) |
| Tax Regime | Value Added Tax (VAT) — Trinidad and Tobago |

### 2.2 Product Categories

1. **Medical Scrubs** — clinical workwear for healthcare professionals
2. **Medical Accessories** — stethoscopes, gloves, masks, nursing accessories
3. **Uniforms** — corporate and institutional uniforms
4. **Healthcare Products** — personal protective equipment, sanitisation, wound care

### 2.3 Sales Channels

| Channel | Status |
|---------|--------|
| Physical Store (POS) | Active (primary) |
| E-Commerce Website | To be built |
| Mobile Apps (PWA, Android, iOS) | To be built |

---

## 3. Business Objectives

### 3.1 Primary Objectives

| ID | Objective | Priority |
|----|-----------|----------|
| OBJ-01 | Replace manual/disparate systems with a single integrated platform | Critical |
| OBJ-02 | Achieve real-time inventory visibility across all channels | Critical |
| OBJ-03 | Launch a fully functional e-commerce presence | High |
| OBJ-04 | Implement a formal loyalty and customer rewards programme | High |
| OBJ-05 | Enable accurate financial reporting and tax compliance (VAT) | Critical |
| OBJ-06 | Provide actionable business intelligence through dashboards | High |
| OBJ-07 | Reduce shrinkage and inventory discrepancies | High |
| OBJ-08 | Enable multi-channel unified checkout and payment processing | High |
| OBJ-09 | Prepare the architecture for franchise and multi-store growth | Medium |
| OBJ-10 | Leverage AI for demand forecasting and customer personalisation | Medium |

### 3.2 Strategic Alignment

The platform must support the following long-term strategic directions:

- **Expansion** — open additional physical stores and warehouses
- **Franchising** — license the retail model to franchise operators
- **Internationalisation** — operate in multiple countries with different tax regimes and currencies
- **Omnichannel** — provide a seamless experience whether a customer shops in-store, online, or via mobile

---

## 4. Stakeholders

### 4.1 Internal Stakeholders

| Role | Responsibilities | System Access |
|------|-----------------|---------------|
| **Super Administrator** | Full platform control; manages all tenants, companies, and stores | All modules, all data |
| **Owner / Business Administrator** | Manages store operations, staff, reports, and financials | All modules within their company |
| **Inventory Clerk** | Receives goods, manages stock adjustments, cycle counts | Inventory module |
| **Sales Representative / Cashier** | Processes POS transactions, handles returns/exchanges | POS, Customer lookup |
| **Customer** | Browses and purchases products online and in-store | Customer portal, e-commerce |

### 4.2 External Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| Suppliers / Vendors | Receive purchase orders; invoice reconciliation |
| Payment Processors | Stripe, local bank transfer |
| Tax Authority (IRD T&T) | VAT compliance and reporting |
| Logistics Partners | Delivery fulfilment for online orders |
| WhatsApp Business API | Receipt and notification delivery |
| Email Service Providers | Transactional and marketing emails |

---

## 5. Current State Analysis

### 5.1 Pain Points

| # | Pain Point | Business Impact |
|---|-----------|----------------|
| P-01 | No real-time inventory visibility | Stockouts, overselling |
| P-02 | Manual stock counting is error-prone | Inventory shrinkage, inaccurate financials |
| P-03 | No e-commerce presence | Lost revenue from online customers |
| P-04 | No formal customer loyalty programme | Low customer retention |
| P-05 | Financial reporting done manually in spreadsheets | Time-consuming, error-prone, audit risk |
| P-06 | No structured purchase order process | Ad-hoc procurement, vendor disputes |
| P-07 | No centralised customer database | Unable to market effectively |
| P-08 | Returns and exchanges managed informally | Revenue leakage, no audit trail |
| P-09 | No staff performance tracking | Inability to incentivise and manage cashiers |
| P-10 | No demand forecasting | Overstock and stockout situations |

### 5.2 Existing Systems

| System | Description | Fate |
|--------|-------------|------|
| Legacy POS | Basic cash register / standalone POS | Replace |
| Spreadsheets | Stock tracking and financial records | Replace |
| WhatsApp | Customer communications | Integrate |
| Manual receipts | Paper receipts | Replace with digital |

---

## 6. Future State Vision

### 6.1 Unified Platform Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   SafeArmor ERP Platform                    │
├──────────────┬──────────────┬───────────────┬──────────────┤
│  E-Commerce  │  Customer    │  Admin        │  Mobile      │
│  Website     │  Portal      │  Portal       │  Apps        │
├──────────────┴──────────────┴───────────────┴──────────────┤
│                        REST API Platform                    │
├──────────┬──────────┬──────────┬──────────┬────────────────┤
│   POS    │ Inventory│   CRM    │Accounting│  BI / Reports  │
├──────────┴──────────┴──────────┴──────────┴────────────────┤
│              PostgreSQL │ Redis │ ElasticSearch             │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 Channel Integration

All channels (POS, e-commerce, mobile) share a single inventory pool. A sale on any channel immediately decrements available stock and updates all other channels in real time via SignalR.

### 6.3 Multi-Tenancy Model

The database schema supports multi-company, multi-store, multi-warehouse deployment from day one. Each record is scoped to a `company_id` and optionally a `store_id`, enabling:

- Franchise operators to have isolated data
- The super administrator to have cross-company visibility
- Future international expansion with per-company currency and tax configuration

---

## 7. Business Requirements

### 7.1 Point of Sale (POS)

| ID | Requirement | Priority |
|----|-------------|----------|
| BR-POS-01 | The system MUST support barcode scanning for product lookup | Must Have |
| BR-POS-02 | The system MUST support QR code scanning | Must Have |
| BR-POS-03 | The system MUST provide a touch-optimised POS interface | Must Have |
| BR-POS-04 | The system MUST operate in offline mode and sync when connectivity is restored | Must Have |
| BR-POS-05 | The system MUST accept cash payments | Must Have |
| BR-POS-06 | The system MUST accept credit card payments | Must Have |
| BR-POS-07 | The system MUST accept debit card payments | Must Have |
| BR-POS-08 | The system MUST accept local bank transfer (Trinidad and Tobago) | Must Have |
| BR-POS-09 | The system MUST support split payments across multiple methods | Should Have |
| BR-POS-10 | The system MUST process returns with receipt and without receipt | Must Have |
| BR-POS-11 | The system MUST process full and partial refunds | Must Have |
| BR-POS-12 | The system MUST process product exchanges | Must Have |
| BR-POS-13 | The system MUST support layaway (deposit + balance payments) | Must Have |
| BR-POS-14 | The system MUST allow transactions to be suspended and resumed | Must Have |
| BR-POS-15 | The system MUST require manager approval for voids, discounts above threshold, and refunds above threshold | Must Have |
| BR-POS-16 | The system MUST control a cash drawer | Must Have |
| BR-POS-17 | The system MUST print receipts via thermal receipt printer | Must Have |
| BR-POS-18 | The system MUST email receipts in PDF format | Must Have |
| BR-POS-19 | The system MUST send receipts via WhatsApp | Should Have |
| BR-POS-20 | The system MUST allow receipt reprints | Must Have |
| BR-POS-21 | The system MUST issue credit notes | Must Have |
| BR-POS-22 | The system MUST apply loyalty points at checkout | Must Have |
| BR-POS-23 | The system MUST allow item-level discounts and order-level discounts | Must Have |
| BR-POS-24 | The system MUST display a customer-facing display during checkout | Should Have |

### 7.2 Inventory Management

| ID | Requirement | Priority |
|----|-------------|----------|
| BR-INV-01 | The system MUST provide real-time inventory levels across all channels | Must Have |
| BR-INV-02 | The system MUST support purchase orders to suppliers | Must Have |
| BR-INV-03 | The system MUST record goods received against purchase orders | Must Have |
| BR-INV-04 | The system MUST allow manual inventory adjustments with reason codes | Must Have |
| BR-INV-05 | The system MUST track damaged inventory separately | Must Have |
| BR-INV-06 | The system MUST support physical inventory counts (full and cycle) | Must Have |
| BR-INV-07 | The system MUST generate automatic reorder suggestions based on min/max thresholds | Must Have |
| BR-INV-08 | The system MUST send low stock alerts | Must Have |
| BR-INV-09 | The system MUST send overstock alerts | Should Have |
| BR-INV-10 | The system MUST support product variants (size, colour, style) | Must Have |
| BR-INV-11 | The system MUST generate and print barcodes | Must Have |
| BR-INV-12 | The system MUST print product labels | Must Have |
| BR-INV-13 | The system MUST support FIFO inventory valuation | Must Have |
| BR-INV-14 | The system MUST support average cost inventory valuation | Must Have |
| BR-INV-15 | The system MUST perform ABC analysis on inventory | Should Have |
| BR-INV-16 | The system MUST track inventory by store and warehouse | Must Have |
| BR-INV-17 | The system MUST support inter-store stock transfers | Should Have |
| BR-INV-18 | The system MUST maintain full audit trail of all inventory movements | Must Have |

### 7.3 Customer Management (CRM)

| ID | Requirement | Priority |
|----|-------------|----------|
| BR-CRM-01 | The system MUST maintain comprehensive customer profiles | Must Have |
| BR-CRM-02 | The system MUST record complete purchase history per customer | Must Have |
| BR-CRM-03 | The system MUST support customer store accounts (credit) | Must Have |
| BR-CRM-04 | The system MUST maintain customer wishlists | Should Have |
| BR-CRM-05 | The system MUST implement a loyalty points programme | Must Have |
| BR-CRM-06 | The system MUST support tiered rewards | Must Have |
| BR-CRM-07 | The system MUST send marketing emails to customer segments | Should Have |
| BR-CRM-08 | The system MUST send SMS notifications | Should Have |
| BR-CRM-09 | The system MUST support customer segmentation by purchase behaviour, tier, and demographics | Should Have |
| BR-CRM-10 | The system MUST allow customers to manage their own profiles via self-service portal | Must Have |

### 7.4 E-Commerce

| ID | Requirement | Priority |
|----|-------------|----------|
| BR-EC-01 | The system MUST provide a public e-commerce website | Must Have |
| BR-EC-02 | The system MUST support customer self-registration | Must Have |
| BR-EC-03 | The system MUST support secure customer login and password reset | Must Have |
| BR-EC-04 | The system MUST provide product search with full-text and filter support | Must Have |
| BR-EC-05 | The system MUST organise products in hierarchical categories | Must Have |
| BR-EC-06 | The system MUST support product filtering by size, colour, price, category | Must Have |
| BR-EC-07 | The system MUST provide customer wishlists | Should Have |
| BR-EC-08 | The system MUST provide a persistent shopping cart | Must Have |
| BR-EC-09 | The system MUST provide a secure multi-step checkout | Must Have |
| BR-EC-10 | The system MUST process online payments (card, PayPal, bank transfer) | Must Have |
| BR-EC-11 | The system MUST provide real-time order tracking | Must Have |
| BR-EC-12 | The system MUST support customer product reviews and ratings | Should Have |
| BR-EC-13 | The system MUST support in-store pickup | Must Have |
| BR-EC-14 | The system MUST support home delivery | Must Have |
| BR-EC-15 | Inventory MUST synchronise in real time between POS and e-commerce | Must Have |
| BR-EC-16 | The system MUST display accurate stock availability online | Must Have |

### 7.5 Accounting

| ID | Requirement | Priority |
|----|-------------|----------|
| BR-ACC-01 | The system MUST maintain a double-entry general ledger | Must Have |
| BR-ACC-02 | The system MUST manage accounts receivable | Must Have |
| BR-ACC-03 | The system MUST manage accounts payable | Must Have |
| BR-ACC-04 | The system MUST record and categorise business expenses | Must Have |
| BR-ACC-05 | The system MUST generate profit and loss statements | Must Have |
| BR-ACC-06 | The system MUST generate balance sheets | Must Have |
| BR-ACC-07 | The system MUST support daily cash reconciliation | Must Have |
| BR-ACC-08 | The system MUST perform automated end-of-day closing | Must Have |
| BR-ACC-09 | The system MUST generate VAT reports compliant with T&T tax law | Must Have |
| BR-ACC-10 | The system MUST generate comprehensive financial reports | Must Have |
| BR-ACC-11 | The system MUST support multiple payment terms for suppliers | Should Have |
| BR-ACC-12 | The system MUST integrate with the POS for automatic journal entry creation | Must Have |

### 7.6 Reporting and Business Intelligence

| ID | Requirement | Priority |
|----|-------------|----------|
| BR-BI-01 | The system MUST provide an executive dashboard with real-time KPIs | Must Have |
| BR-BI-02 | The system MUST provide interactive sales analytics charts | Must Have |
| BR-BI-03 | The system MUST provide inventory analytics (turnover, dead stock, etc.) | Must Have |
| BR-BI-04 | The system MUST provide employee performance reporting | Must Have |
| BR-BI-05 | The system MUST provide refund analysis | Must Have |
| BR-BI-06 | The system MUST provide customer analytics and cohort analysis | Should Have |
| BR-BI-07 | The system MUST provide tax reports for submission | Must Have |
| BR-BI-08 | The system MUST support report export in PDF and Excel formats | Must Have |
| BR-BI-09 | The system MUST provide scheduled report delivery via email | Should Have |

### 7.7 AI and Intelligent Features

| ID | Requirement | Priority |
|----|-------------|----------|
| BR-AI-01 | The system MUST provide AI-driven sales forecasting | Should Have |
| BR-AI-02 | The system MUST provide demand forecasting per product and category | Should Have |
| BR-AI-03 | The system MUST provide inventory optimisation recommendations | Should Have |
| BR-AI-04 | The system MUST provide personalised product recommendations per customer | Should Have |
| BR-AI-05 | The system MUST provide a natural language BI assistant | Could Have |
| BR-AI-06 | The system MUST include fraud detection for anomalous transactions | Should Have |
| BR-AI-07 | The system MUST support natural language report generation | Could Have |

### 7.8 Notifications

| ID | Requirement | Priority |
|----|-------------|----------|
| BR-NOT-01 | The system MUST send email alerts for low stock events | Must Have |
| BR-NOT-02 | The system MUST send email alerts for inventory issues (damaged goods, write-offs) | Must Have |
| BR-NOT-03 | The system MUST send email alerts for refund requests requiring approval | Must Have |
| BR-NOT-04 | The system MUST send email alerts for new purchase orders | Must Have |
| BR-NOT-05 | The system MUST send a daily operations summary email | Should Have |
| BR-NOT-06 | The system MUST send email alerts for failed payment transactions | Must Have |
| BR-NOT-07 | The system MUST support real-time in-app notifications | Must Have |

### 7.9 Security

| ID | Requirement | Priority |
|----|-------------|----------|
| BR-SEC-01 | The system MUST implement role-based access control (RBAC) with granular permissions | Must Have |
| BR-SEC-02 | The system MUST support two-factor authentication (2FA) | Must Have |
| BR-SEC-03 | The system MUST use JWT with refresh tokens for API authentication | Must Have |
| BR-SEC-04 | The system MUST maintain immutable audit logs of all user actions | Must Have |
| BR-SEC-05 | The system MUST encrypt all sensitive data at rest and in transit | Must Have |
| BR-SEC-06 | The system MUST implement API rate limiting | Must Have |
| BR-SEC-07 | The system MUST protect against OWASP Top 10 vulnerabilities | Must Have |
| BR-SEC-08 | The system MUST implement CSRF protection | Must Have |
| BR-SEC-09 | The system MUST implement XSS protection | Must Have |
| BR-SEC-10 | The system MUST prevent SQL injection | Must Have |
| BR-SEC-11 | The system MUST implement a backup strategy with point-in-time recovery | Must Have |
| BR-SEC-12 | The system MUST have a documented disaster recovery plan | Must Have |

### 7.10 Mobile

| ID | Requirement | Priority |
|----|-------------|----------|
| BR-MOB-01 | The system MUST provide a Progressive Web App (PWA) for customers | Must Have |
| BR-MOB-02 | The system MUST provide a native Android application | Should Have |
| BR-MOB-03 | The system MUST provide a native iOS application | Should Have |
| BR-MOB-04 | All mobile apps MUST consume the same REST API as the web platform | Must Have |
| BR-MOB-05 | The mobile apps MUST support push notifications | Should Have |

---

## 8. Business Rules

| ID | Rule |
|----|------|
| BRU-01 | A product can exist in multiple categories but must have exactly one primary category |
| BRU-02 | Inventory quantity can never go below zero at the store level |
| BRU-03 | A refund can only be processed against an existing completed sale |
| BRU-04 | Refunds above TTD 500 require manager approval |
| BRU-05 | Discounts above 20% require manager approval |
| BRU-06 | A void transaction can only be processed on the same business day as the original sale |
| BRU-07 | Loyalty points are earned at the rate of 1 point per TTD 10 spent |
| BRU-08 | Loyalty points cannot be applied to purchases where the cart total is below TTD 50 |
| BRU-09 | A layaway requires a minimum deposit of 30% of the total amount |
| BRU-10 | Layaway balances must be paid within 90 days or the deposit is forfeited |
| BRU-11 | A customer store account cannot exceed its assigned credit limit |
| BRU-12 | VAT is charged at the current Trinidad and Tobago rate (12.5%) on applicable products |
| BRU-13 | A purchase order must be approved by a manager before being sent to the supplier |
| BRU-14 | Goods received must be reconciled against the original purchase order |
| BRU-15 | An inventory count discrepancy above TTD 1,000 in value requires owner review |
| BRU-16 | Product prices include VAT for display purposes; the system stores prices exclusive of VAT |
| BRU-17 | A cashier session must be opened with a declared opening float before sales can begin |
| BRU-18 | A cashier session must be closed and reconciled at the end of each shift |
| BRU-19 | An employee can only have one active cashier session at a time |
| BRU-20 | All financial transactions must be recorded in the functional currency (TTD) |

---

## 9. Constraints

### 9.1 Technical Constraints

| ID | Constraint |
|----|-----------|
| TC-01 | Frontend must use Next.js, React, TypeScript, and TailwindCSS |
| TC-02 | Backend must use ASP.NET Core 9 with Clean Architecture |
| TC-03 | Primary database must be PostgreSQL |
| TC-04 | Caching must use Redis |
| TC-05 | File storage must use Azure Blob Storage |
| TC-06 | Real-time features must use SignalR |
| TC-07 | Full-text search must use ElasticSearch |
| TC-08 | Infrastructure must be containerised with Docker and orchestrated with Kubernetes |
| TC-09 | Cloud platform must be Microsoft Azure |
| TC-10 | CI/CD must use GitHub Actions |

### 9.2 Business Constraints

| ID | Constraint |
|----|-----------|
| BC-01 | The platform must comply with Trinidad and Tobago VAT legislation |
| BC-02 | The platform must support the Trinidad and Tobago Dollar (TTD) as primary currency |
| BC-03 | The platform must support local bank transfer payment methods used in T&T |
| BC-04 | Receipt formats must comply with local fiscal requirements |
| BC-05 | Customer data must be handled in compliance with applicable data protection laws |

### 9.3 Operational Constraints

| ID | Constraint |
|----|-----------|
| OC-01 | The POS must function without internet connectivity (offline mode) |
| OC-02 | The system must achieve 99.9% uptime for e-commerce and 99.99% for POS core functions |
| OC-03 | POS transaction response time must be under 500ms under normal load |
| OC-04 | E-commerce page load time must be under 3 seconds for the 90th percentile |

---

## 10. Assumptions

| ID | Assumption |
|----|-----------|
| A-01 | The client will provide access to payment gateway credentials before integration testing |
| A-02 | The client's physical store has reliable internet connectivity with a backup 4G connection |
| A-03 | The client will procure compatible barcode scanners and receipt printers |
| A-04 | The WhatsApp Business API will be approved for the client's business account |
| A-05 | Initial product catalogue data will be provided in a structured format (CSV/Excel) |
| A-06 | The initial deployment will serve a single store with a single warehouse |
| A-07 | The client will manage their own Azure subscription |
| A-08 | Existing customer data (if any) will be migrated during onboarding |

---

## 11. Dependencies

| ID | Dependency | Type | Risk |
|----|-----------|------|------|
| D-01 | Stripe payment gateway | External | Medium |
| D-02 | WhatsApp Business API | External | Medium |
| D-03 | Email service (Resend / SendGrid) | External | Low |
| D-04 | Microsoft Azure services | External | Low |
| D-05 | ElasticSearch cluster | Infrastructure | Medium |
| D-06 | Redis cluster | Infrastructure | Low |
| D-07 | SMS gateway (Digicel / TSTT) | External | Medium |
| D-08 | Barcode scanner hardware | Hardware | Low |
| D-09 | Receipt printer hardware | Hardware | Low |

---

## 12. Success Criteria

| ID | Criterion | Measurement |
|----|-----------|-------------|
| SC-01 | Full inventory visibility | Zero stockouts due to system unawareness within 90 days of go-live |
| SC-02 | E-commerce launch | Online store live and processing orders within project timeline |
| SC-03 | POS adoption | 100% of in-store transactions processed through new POS within 30 days of go-live |
| SC-04 | Reporting accuracy | Financial reports reconcile to within 0.01% of manual records |
| SC-05 | System performance | POS response under 500ms; e-commerce under 3s at 90th percentile |
| SC-06 | Uptime | 99.9% monthly uptime for e-commerce; 99.99% for POS offline mode |
| SC-07 | Security | Zero critical or high vulnerabilities in pre-go-live security assessment |
| SC-08 | User adoption | All staff trained and proficient before go-live |
| SC-09 | Data integrity | Zero data loss during migration and go-live |
| SC-10 | Customer satisfaction | Customer self-service portal active; loyalty programme enrolled customers > 50 within 60 days |

---

## 13. Risks

| ID | Risk | Likelihood | Impact | Mitigation |
|----|------|-----------|--------|-----------|
| R-01 | WhatsApp Business API approval delayed | Medium | Low | Use email receipt as fallback; pursue API in parallel |
| R-02 | Payment gateway integration complexity | Low | High | Allocate dedicated sprint; use Stripe test mode first |
| R-03 | Staff resistance to new system | Medium | High | Change management plan; early training; champion selection |
| R-04 | Data migration errors from legacy system | Medium | High | Automated validation scripts; parallel run period |
| R-05 | Hardware compatibility issues (scanner/printer) | Low | Medium | Test with recommended hardware list before purchase |
| R-06 | Scope creep expanding phase deliverables | High | Medium | Strict phase approval gates; formal change control |
| R-07 | Azure cost overrun | Low | Medium | Cost alerts; right-sized dev/staging environments |
| R-08 | Offline mode sync conflicts | Medium | High | Conflict resolution strategy defined in SRS; extensive testing |

---

## 14. Glossary

| Term | Definition |
|------|-----------|
| **BRS** | Business Requirements Specification — this document |
| **SRS** | Software Requirements Specification |
| **RBAC** | Role-Based Access Control |
| **POS** | Point of Sale — the in-store transaction terminal |
| **SKU** | Stock Keeping Unit — a unique identifier for a product variant |
| **FIFO** | First In, First Out — inventory costing method |
| **VAT** | Value Added Tax — T&T indirect tax at 12.5% |
| **TTD** | Trinidad and Tobago Dollar — the functional currency |
| **2FA** | Two-Factor Authentication |
| **JWT** | JSON Web Token |
| **CRM** | Customer Relationship Management |
| **BI** | Business Intelligence |
| **PWA** | Progressive Web App |
| **ERP** | Enterprise Resource Planning |
| **KPI** | Key Performance Indicator |
| **EOD** | End of Day — daily financial close process |
| **ABC Analysis** | Inventory categorisation by value contribution (A = high, B = medium, C = low) |
| **Credit Note** | A document issued to a customer authorising a store credit |
| **Layaway** | A payment plan where goods are reserved upon deposit and released upon full payment |
| **Shrinkage** | Inventory loss due to theft, damage, or administrative error |
| **COGS** | Cost of Goods Sold |
| **IRD** | Inland Revenue Division — T&T tax authority |

---

*End of Document — BRS-001 v1.0*

*Review and approval required before proceeding to Phase 2 (Software Requirements Specification).*
