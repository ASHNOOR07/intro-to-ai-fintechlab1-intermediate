# Lab 1: FinTech & AI Prompt Engineering Tasks

---

## Task 1: EMI Explanation with Verification

### 1. Initial Prompt
> "Explain EMI to a first-year BBA FinTech student in 50 words."

**AI Output:**
> "EMI (Equated Monthly Installment) is a fixed amount that a borrower pays to a bank or financial institution every month to repay a loan. It includes two parts: principal amount (original loan) and interest (extra money charged by the lender). EMI helps borrowers repay loans in smaller, manageable monthly payments."

### 2. Calculation Prompt
> "Calculate the EMI for a personal loan of ₹2,50,000 at 14% annual interest for 24 months. Show the EMI formula, monthly interest rate and calculation steps. Give the monthly EMI, total amount to be repaid and total interest in a table. Round the answers to two decimal places."

**AI Output (Cleaned Text):**
* **Loan Amount (P):** ₹2,50,000
* **Annual Interest Rate:** 14%
* **Tenure (N):** 24 months

**Calculation Steps:**
1. **Monthly Interest Rate (R):** `14 ÷ (12 × 100) = 0.011667`
2. **EMI Formula:** `EMI = [P × R × (1 + R)^N] / [(1 + R)^N − 1]`
3. **Substituting the Values:** `EMI = [2,50,000 × 0.011667 × (1.011667)^24] / [(1.011667)^24 − 1] = ₹12,003.22`
4. **Total Repayment:** `₹12,003.22 × 24 = ₹2,88,077.30`
5. **Total Interest:** `₹2,88,077.30 − ₹2,50,000 = ₹38,077.30`

| Particulars | Amount |
| :--- | :--- |
| Monthly EMI | ₹12,003.22 |
| Total Repayment | ₹2,88,077.30 |
| Total Interest | ₹38,077.30 |

### 3. Manual & Excel Verification
* **Loan amount (P):** ₹2,50,000
* **Annual interest rate:** 14%
* **Time (n):** 24 months
* **Monthly interest rate (r):** `14 ÷ 12 ÷ 100 = 0.0116667`
* **Excel Formula Used:** `=PMT(14%/12, 24, -250000)`

| Particulars | AI Output | Excel Check | Difference |
| :--- | :--- | :--- | :--- |
| Monthly EMI | ₹12,003.22 | ₹12,003.22 | ₹0.00 |
| Total Repayment (24 months) | ₹2,88,077.30 | ₹2,88,077.30 *(₹2,88,077.28 using rounded EMI)* | ₹0.00 *(or ₹0.02)* |
| Total Interest | ₹38,077.30 | ₹38,077.30 *(₹38,077.28 using rounded EMI)* | ₹0.00 *(or ₹0.02)* |

**Note on Rounding:** Keeping the full unrounded decimal (`12003.2208...`) in Excel matches the AI's total repayment of ₹2,88,077.30. Multiplying the rounded ₹12,003.22 by 24 gives ₹2,88,077.28 (a ₹0.02 rounding variance).

### 4. Revised Prompt & Improvements
> **Revised Prompt:** "Calculate the EMI for a personal loan of ₹2,50,000 at 14% annual interest for 24 months. Write all formulas and steps in simple plain text without using LaTeX code. Do not round intermediate values during calculation—only round the final answers to two decimal places. Present the Monthly EMI, Total Repayment, and Total Interest in a summary table."

* **What Improved:** Eliminated raw LaTeX formatting tags (`\frac`, `\boxed`) for cleaner readability and prevented intermediate rounding errors from carrying over into final totals.
* **Conclusion:** The AI calculation matches the manual and Excel verification.

---

## Task 2: Complaint Classification

### 1. Input Requirements
Classify eight fictional banking complaints into one of three categories (`Payments`, `Loans`, `KYC/Account`) or flag unclear items as `Needs review` using a zero-shot prompt and table output.

### 2. Zero-Shot Prompt Used
```text
You are a banking customer complaint classification system. Your task is to classify each customer complaint into exactly ONE of the following categories:
1. Payments: Includes UPI payment failures, failed card transactions, duplicate payment deductions, delayed refunds and other payment-related issues.
2. Loans: Includes EMI deductions, loan charges, interest rates, credit limits, loan applications and loan-related disputes.
3. KYC/Account: Includes KYC verification, PAN-related problems, login issues, mobile number changes and account access problems.
4. Needs review: Use this label only when the complaint is unclear or there is insufficient information to confidently identify its main issue.

Instructions:
- Assign only one primary category to each complaint.
- Do not create additional categories.
- Do not assume information that is not provided.
- Focus on the main issue rather than individual keywords.
- Give a short explanation for each classification.
- Maintain consistent classification throughout.

Output Format: Create a table containing:
Complaint No. | Customer Complaint | Category | Reason
