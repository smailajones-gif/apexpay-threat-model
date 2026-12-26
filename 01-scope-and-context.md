# Phase 1: Scope and Context – ApexPay Wallet

*Fictional company, created for practice. All figures are simulated.*

## 1. System description
**Purpose:** ApexPay is a mobile wallet that lets customers link bank accounts and cards to make payments.

**Users:** Customers (mobile app) and support agents (admin portal, including payout changes).

**Volume:** 400,000 active users; $90M in monthly payments (about $225 per user).

**In scope:** API gateway, Auth service, Payments service, Admin portal, Customer PII DB, Ledger DB, Logs/SIEM, and data flows F1–F9.

**Out of scope:** Internal systems of the bank-linking aggregator and card processor. The connections to them (F6, F7) are in scope.

**Compliance drivers**
| Driver | Why it applies |
|---|---|
| PCI DSS v4.0.1 | Card payments |
| GLBA | Customer financial information |
| State privacy laws | Residents' personal information |
| SOC 2 | Assurance for partners and customers |

## 2. Critical assets
| Asset | Classification | Location | Main concern |
|---|---|---|---|
| Cardholder data | Restricted | Card processor, F7 | Confidentiality |
| Bank tokens | Restricted | Customer PII DB, F5, F6 | Confidentiality |
| Customer PII | Confidential | Customer PII DB, F1, F5 | Confidentiality |
| Transaction ledger | Restricted | Ledger DB, F4 | Integrity |
| Admin credentials | Restricted | Admin portal, F8 | Confidentiality |

## 3. Stakeholders
| Stakeholder | Interest |
|---|---|
| CISO (sponsor) | Overall risk; approves the results |
| VP Payments Engineering | Builds and fixes controls |
| Head of Fraud | Account takeover and payment fraud |
| DPO / Privacy | Use and protection of personal data |
| Vendor Management | Aggregator and processor risk |
| Internal Audit | Evidence that controls work |

## 4. Assumptions
| # | Assumption | If wrong | How to check |
|---|---|---|---|
| A1 | AWS manages physical security | Data center controls become our gap | AWS SOC 2 report |
| A2 | The processor tokenizes card data; ApexPay never stores card numbers | PCI scope grows | Processor's PCI attestation; data flow review |
| A3 | Support agents use MFA | Payout changes are exposed | Admin portal settings |
| A4 | Data is encrypted in transit and at rest | Data could be read if intercepted or stolen | Configuration review |
