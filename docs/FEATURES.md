# EMI Health — Feature Specification

A comprehensive breakdown of the verified product capabilities, financial calculation models, and analytical tools in the EMI Health mobile application.

---

## 1. Financial Health Score (0–100)

The core diagnostic pillar of EMI Health is its proprietary, multi-variable Financial Health Score. Unlike traditional credit scores (which primarily measure how profitable you are to lenders), EMI Health's score measures **how resilient your household is against financial strain**.

### Core Scoring Factors
1. **Obligation Burden Ratio (Weight: ~40%)**:
   $$\text{Obligation Burden} = \frac{\sum \text{Monthly EMIs \& Mandatory Payments}}{\text{Reliable Monthly Income}} \times 100$$
   - **Ideal (< 30%)**: Minimal debt strain; strong borrowing health.
   - **Moderate (30% – 45%)**: Manageable obligations; cautious expansion room.
   - **Strained (45% – 60%)**: Elevated risk; vulnerability to unexpected expenses.
   - **Critical (> 60%)**: Overleveraged; high probability of default during emergencies.

2. **Emergency Runway Coverage (Weight: ~30%)**:
   $$\text{Runway (Months)} = \frac{\text{Liquid Emergency Savings}}{\sum \text{Monthly EMIs} + \text{Essential Fixed Living Costs}}$$
   - **Low (< 2 Months)**: High vulnerability.
   - **Adequate (3 – 6 Months)**: Standard safety cushion.
   - **Robust (> 6 Months)**: Excellent shock absorption capacity.

3. **Free Cash Flow Margin (Weight: ~20%)**:
   - Evaluates remaining discretionary income after servicing both debt obligations and mandatory living costs (housing, groceries, insurance, utilities).

4. **Debt Concentration & Diversity (Weight: ~10%)**:
   - Accounts for high-cost revolving debt (credit cards and unsecured personal loans) versus collateralized debt (mortgages).

### Health Score Bands
- **🟢 Prime (80 – 100)**: Exceptional cash flow buffer, comprehensive emergency runway, and low obligation burden.
- **🟡 Healthy (60 – 79)**: Stable financial foundation; obligations are well-managed with adequate savings cushion.
- **🟠 Stretched (40 – 59)**: Debt obligations consume a significant portion of income; building cash reserves is urgent.
- **🔴 Critical (< 40)**: Severe financial vulnerability; immediate debt consolidation or restructuring required.

---

## 2. Multi-Loan Portfolio Management

Users can catalog their complete liabilities in a unified dashboard:
- **Supported Liability Types**:
  - Home Mortgages
  - Automobile Loans
  - Personal Unsecured Loans
  - Student / Education Loans
  - Credit Card Revolving Balances
  - Buy-Now-Pay-Later (BNPL) Installments
  - Custom / Private Borrowing
- **Per-Loan Attributes**:
  - Principal Borrowed & Outstanding Balance
  - Fixed or Floating Annual Interest Rate (APR)
  - Monthly Installment Amount (EMI)
  - Total and Remaining Tenure (Months)
  - Monthly Payment Due Date
- **Portfolio Aggregations**:
  - Total Monthly Outflow across all active loans
  - Weighted Average Interest Rate
  - Total Lifetime Interest Payable across all commitments

---

## 3. Precision EMI & Amortization Engine

EMI Health provides an institutional-grade calculation engine for standard banking amortizations:

### Standard Banking Formula
$$\text{EMI} = \frac{P \times r \times (1 + r)^n}{(1 + r)^n - 1}$$
*Where:*
- $P$ = Principal loan amount
- $r$ = Monthly interest rate ($\frac{\text{Annual Rate}}{12 \times 100}$)
- $n$ = Loan tenure in months

### Key Outputs
- **Total Interest Payable**: Precise lifetime interest cost over the scheduled loan duration.
- **Total Amount Payable**: Combined principal plus cumulative interest.
- **Visual Ratio Donut**: Immediate breakdown of principal borrowed vs. interest overhead.
- **Detailed Month-by-Month Amortization**: Complete payment schedule highlighting the progressive shift from interest-heavy payments in early years to principal-heavy payments near maturity.

---

## 4. What-If Stress Testing Laboratory

The Stress Testing Lab allows users to explore financial scenarios safely in a sandboxed, non-destructive environment:

### Scenario A: Interest Rate Shock
- Simulates floating-rate increases (+0.5%, +1.0%, +2.0%).
- Demonstrates immediate impact on monthly EMI requirements or tenure extension.
- Quantifies additional total lifetime interest caused by macroeconomic rate hikes.

### Scenario B: Income Disruption
- Models sudden household income contractions (-10%, -20%, -30%).
- Immediately updates the Obligation Burden ratio and recalculates emergency runway under reduced cash flow.

### Scenario C: Prepayment Acceleration
- Calculates the compounding benefit of injecting a one-time lump sum or regular monthly overpayments.
- Visualizes total interest saved and exact months shaved off the loan lifecycle.

### Scenario D: Prospective New Loan Evaluation
- Evaluates the feasibility of taking on an additional loan before submitting a credit application.
- Shows projected drop or change in the overall Financial Health Score.

---

## 5. Emergency Buffer & Runway Diagnostics

- Evaluates liquid funds strictly separated from illiquid assets or long-term investments.
- Continuously calculates exactly how many months the household can maintain all debt obligations and living essentials in the event of total income cessation.
- Provides dynamic milestones (e.g. *"Target 3 Months: ₹45,000 to reach Healthy buffer"*).

---

## 6. Zero-Telemetry CSV Export

- Generates an in-memory CSV summary of user loans, income parameters, and health scores.
- **Privacy Mechanism**: Rather than writing unencrypted files to local storage or external shares, records are formatted into the device clipboard.
- **Security Confirmation Dialog**: Alerts the user with an explicit privacy warning before unencrypted financial data is placed onto the system clipboard.
