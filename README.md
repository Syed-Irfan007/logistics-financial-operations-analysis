# Logistics Financial Operations & Working Capital Analysis

**Syed Irfan A** · Independent portfolio project · Excel, Power Query, Power BI and DAX

**Five customers accounted for 80% of overdue receivables.** Of the ₹1.55 crore overdue, customer C003 alone owed ₹62.41 lakh. I built a two-page Power BI report to help a logistics finance team decide which customers to contact first and which supplier payments to investigate.

The analysis covers **4,654 trips** booked between **18 March 2019 and 28 August 2020**. All amounts are in Indian rupees.

## Dashboard overview

### Page 1 – Financial Performance & Collections

![Financial Performance and Collections](05_Screenshots/Collections.png)

### Page 2 – Fleet Payables & Dispute Risk

![Fleet Payables and Dispute Risk](05_Screenshots/Fleet%20Payables%20%26%20Disputes.png)

### Key Performance Indicators

| Collections | Result | Fleet Payables & Disputes | Result |
|---|---:|---|---:|
| Total trips | 4,654 | Outstanding payables | ₹18.56 lakh |
| Total invoiced | ₹13.42 crore | Fleet advances | ₹10.38 crore |
| Total collections | ₹6.65 crore | Balance payments | ₹1.66 crore |
| Outstanding receivables | ₹6.76 crore | Trips with advance discrepancies | 141 |
| Overdue receivables | ₹1.55 crore | Trips pending proof of delivery | 50 |
| Collection efficiency | 49.56% | Open disputes | 90 |

- **Collections** shows weekly receipts, receivables ageing, overdue customers and trip distribution. Filter by customer to investigate an account.
- **Fleet Payables & Disputes** shows weekly payments, proof of delivery (POD), supplier balances, dispute outcomes and follow-up performance. Filter by supplier to review exceptions.

The date slicer selects trips by booking date. Weekly payment trends use payment dates.

## Findings and recommended actions

| Finding | Recommended action |
|---|---|
| C003, C010, C006, C002 and C022 owed approximately ₹1.24 crore in overdue invoices. | Start with C003 and assign a collection owner and next contact date to each account. |
| Actual fleet advances fell ₹1,31,575 short of target across 141 trips. | Check the agreed advance terms and payment records for each flagged trip before settlement. |
| The 50 trips awaiting POD accounted for ₹3,73,080 in outstanding payables. | Follow up on missing documents and confirm which balances are eligible for payment. |
| Of 671 disputes, 90 remained open for ₹1,08,170. Damage or shortage accounted for 28 open cases. | Review the supporting documents for those 28 cases and assign resolution dates. |

## How I built and validated the report

1. **Excel** — Built accounts receivable (AR) and accounts payable (AP) trackers using XLOOKUP, SUMIFS and conditional formulas. Summed payments by trip so multiple payments did not duplicate the trip balance.
2. **Power Query** — Prepared seven tables comprising 37,800 rows. Trips, Financials, AR and AP each contained 4,654 rows. Payments contained 13,398, Disputes 671 and Followups 5,115.
3. **Power BI and DAX** — Created 12 KPI measures and tested the report against Excel totals and DAX query results. Selecting supplier S006 returned the expected 222 trips, ₹2,39,130 outstanding and nine trips awaiting POD.

### Reconciliation checks

| Metric | Calculation | Result |
|---|---|---:|
| Outstanding AR | Invoiced amount − collections − approved credits | ₹6,76,45,355 |
| Outstanding AP | Fleet charges − advances − balance payments − deductions | ₹18,56,385 |
| Collection efficiency | Collections ÷ (invoiced amount − approved credits) | 49.56% |

Both AR and AP reconciled with **₹0 variance** using unrounded amounts. The dashboard rounds large amounts to lakhs and crores.

## Interpretation limits

- **Payment promises** were recorded on 3,594 of 5,115 follow-ups (70.26%). Measuring actual recovery requires matching those promises to subsequent receipts.
- **Regional comparisons** are limited because 4,493 of 4,654 trips were classified as Other. Route and origin provide more detail for geographic analysis.
