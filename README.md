# Supplier Payments Audit

An internal audit of 9,947 supplier payments worth €13.2 million, made by a simulated car rental company between January and November 2026. I tested every payment using SQL and Python instead of checking a sample.

**[Read the full report](Supplier%20Payments%20Audit%20Report.pdf)**

## What I found

| Finding | Rating | Value to check |
|---|---|---|
| A supplier shares a bank account with an employee who works in payments | High | €112,193.32 |
| 15 payments may have been split to stay under the €5,000 approval limit | High | €73,782.77 |
| 16 payments were approved by the person who created them | High | €35,997.35 |
| 18 invoices may have been paid twice, 6 of them with a retyped invoice number | Medium | €27,157.00 |

One manager appears in two of the four findings. None of this proves fraud. The report explains the risk, a possible innocent explanation and a recommendation for each finding.

## Checking AI against my own judgement

ChatGPT and I each reviewed the same 50 payment descriptions. We agreed on 49. I flagged the other one, and the full payment record showed that the supplier did not fit the purchase. A description alone was not enough, for me or for the AI.

## Files

| File | What it is |
|---|---|
| `Supplier Payments Audit Report.pdf` | Findings and recommendations |
| `supplier_payments_audit.ipynb` | The tests, code and results |
| `risk_control_matrix.xlsx` | The risks, controls and tests |
| `audit_exceptions.xlsx` | Every item the tests flagged |
| `ai_review_sample.csv` | The 50 descriptions, with ChatGPT's answers and mine |
| `payments.csv`, `suppliers.csv`, `employees.csv` | The simulated data |

## Tools

SQL (SQLite), Python (pandas), Google Colab, Excel, ChatGPT

## About this project

The company, people and data are not real. The dataset was created with AI, with problems hidden in it for me to find. I ran all the tests and checked the results myself.

**Itohan Obanor**, December 2026
