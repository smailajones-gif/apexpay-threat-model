# Phase 2: Diagram Walkthrough – ApexPay Wallet

**Date:** December 27, 2026
**Type:** Simulated walkthrough (practice project)
**Reviewer:** "Sam", fictional payments engineer
**Diagram reviewed:** Level 1 DFD

## Q1. What happens when a customer makes a payment?
The customer's request enters through the API Gateway (F1), which passes it to the Auth Service (F2). Auth checks the customer's identity against the customer database (F5), using a one-time code as a second factor. Once verified, the request goes to the Payments Service (F3), which runs fraud checks. It then takes the payment through the bank-linking aggregator (F6) or the card processor (F7), depending on how the customer pays. Finally, it records the transaction in the Ledger DB (F4).

## Q2. Where does the card number go first? Does it pass through the API Gateway?
Yes, as drawn. F1 is the only flow leaving the customer, so the card number enters through the API Gateway. It would then pass through Auth (F2) and Payments (F3) to the Card Processor (F7), which replaces it with a card token.

**Finding:** ApexPay may never store the card number, but it still handles it before it is tokenized. That brings the API Gateway, Auth Service, and Payments Service into PCI DSS scope.

**Recommendation:** Have the mobile app send the card number directly to the Card Processor, so ApexPay only receives the token.

**Not shown:** Where the card token is stored.

## Q3. How does a support agent prove who they are?
Not shown. Support agents reach the Admin Portal from the internet (F8), but there is no flow between the Admin Portal and the Auth Service.

**Finding:** Support agent authentication is not documented. The Admin Portal can change payouts, so a stolen agent login could be used to redirect money (Spoofing).

**Recommendation:** Require company single sign-on with MFA (such as Duo), limit portal access to the company network or VPN, and require a second person to approve payout changes.

## Q4. Do Payments and Auth send logs?
Not shown. Only the Admin Portal sends events to Logs/SIEM (F9). Payments writes transaction records to the Ledger DB (F4) and Auth uses the Customer PII DB (F5), but these are business records, not security logs.

**Finding:** No security logging is shown for the API Gateway, Auth Service, or Payments Service. Disputed payments would be hard to investigate (Repudiation), and attacks could go unnoticed.

**Recommendation:** Send login attempts, MFA results, fraud check results, and payment events to Logs/SIEM. Never log passwords, one-time codes, tokens, or full card numbers.

## Q5. How does Payments get the bank tokens?
Not shown. The aggregator creates a bank token when a customer links an account, and it is stored in the Customer PII DB. Payments needs it for F6, but only the Auth Service connects to that database (F5).

**Finding:** The path bank tokens take to the Payments Service is not documented, so it is unclear which services can access them (Information disclosure).

**Recommendation:** Store bank tokens separately from PII, encrypt them, and allow only the Payments Service to read them.

## Changes needed to the diagram
- Confirm how card numbers reach the Card Processor. If they go directly, add a flow from Customer to Card Processor.
- Show where card tokens are stored.
- Show how support agents are authenticated before they reach the Admin Portal.
- Add log flows from the API Gateway, Auth Service, and Payments Service to Logs/SIEM.
- Show how the Payments Service gets bank tokens.

## Result
The Level 1 DFD was reviewed on December 27, 2026 (simulated). The main payment path was confirmed. Four gaps were found: card number handling, support agent authentication, security logging, and bank token access. These carry forward into the threat analysis.
