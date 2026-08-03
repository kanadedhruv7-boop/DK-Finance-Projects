Main Overview.md](https://github.com/user-attachments/files/30672668/README.4.md)
# Copula-Based Credit Portfolio Risk Model

A single-factor Gaussian copula (Vasicek) model simulating correlated defaults across a
portfolio of MSME-style loans, estimating Expected Loss, Unexpected Loss, and Economic Capital
validated against Basel's closed-form IRB (Internal Ratings-Based) capital formula.

![Dashboard](hero_dashboard.png)

## What this is

Individual credit scoring  estimating one borrower's Probability of Default is only half the
risk picture for a lender. The other half is **portfolio-level risk**: whether borrowers tend to
default *together* when economic conditions turn, which is what actually determines how much
capital a lender needs to hold to survive a bad year. This project builds that second half from
first principles, using the same conceptual framework (the single-factor Gaussian copula /
Vasicek model) that underlies Basel II/III regulatory capital requirements for credit risk.

It extends earlier independent research on MSME credit-risk assessment (a rule-based
creditworthiness scoring engine) into a full portfolio risk model  moving from "is this borrower
likely to default" to "what does a portfolio of these borrowers' losses look like in a bad year,
and how much capital should be held against it."
## Why this project
Banks don't just carry default risk on individual MSME loans they carry exposure to whole sectors moving together when things turn, and a book that looks fine loan-by-loan can still leave a bank short on capital if nobody's actually checked how correlated that exposure is.

This project asks that question directly: not "will this borrower default," but "what does this whole book lose in a bad year, and is the capital held against it enough?" That's the core work I sought to automate.
## Running it

Open `Copy_of_Projectipynb.ipynb` in Google Colab and run all cells top to bottom 
Phase 1 (portfolio construction) must be completed before Phase 2 (simulation) can run, 
since Phase 2 loads the CSV Phase 1 generates.*NOTE* in real-world use case, forgo Phase 1 and upload data CSV directly into Phase 2 to generate results

## Methodology

1. **Synthetic MSME loan portfolio**_(300 loans)sector, exposure (EAD), individual PD, and LGD,
   calibrated to plausible MSME lending ranges rather than fitted to real loan-level data (which
   wasn't available for this project).
2. **Basel-consistent asset correlation**_each loan's correlation with the systemic factor is
   derived from Basel's own PD-dependent formula, with the SME size discount applied, rather than
   an arbitrary assumption.
3. **Monte Carlo simulation** (20,000 scenarios) of the single-factor Gaussian copula one shared
   systemic factor per scenario, one idiosyncratic shock per loan, defaults triggered when a
   loan's simulated asset value crosses its PD-implied threshold.
4. **Risk metrics**_Expected Loss, Unexpected Loss, and 99.9% Economic Capital from the
   simulated loss distribution.
5. **Validation**_simulated Economic Capital compared against Basel's closed-form Asymptotic
   Single Risk Factor (ASRF) formula, with the gap between the two explained by portfolio
   granularity rather than treated as noise.
6. **Sensitivity analysis**_how much the capital estimate moves under different correlation
   assumptions, since correlation is the most debated input in real credit portfolio models.


## Key results

| Metric | Value (INR lakhs) |
|---|---|
| Total portfolio exposure | 5177.9 |
| Expected Loss | ~141.45 (2.73% of exposure) |
|Unexpected | Loss|92.6 
| Simulated Economic Capital (99.9%) | ~443.02 (9.2% of exposure) |
| Analytical Economic Capital (Basel ASRF) | ~480.15 |
| Gap (simulated vs analytical) | ~+8% — attributable to finite portfolio granularity |



## The theoretical basis of this project are
- Merton structural credit risk model
- Vasicek single-factor model
- Gaussian copula
- Basel II/III IRB (Internal Ratings-Based) framework
- Asymptotic Single Risk Factor (ASRF) formula
- Monte Carlo simulation
- Probability of Default (PD), Loss Given Default (LGD), Exposure at Default (EAD)
- Expected Loss / Unexpected Loss / Economic Capital

## Known limitations

- **Synthetic data.** The portfolio is calibrated to plausible ranges, not fitted to real MSME
  loan-level data. The methodology transfers directly to real data; the specific numbers here are
  illustrative.
- **Single systemic factor.** Real bank credit risk models typically use multiple factors
  (sector, region) with their own cross-correlations. Single-factor is the same simplification
  Basel itself uses for regulatory capital, so it's a defensible starting point, not a shortcut
  unique to this project.
- **Gaussian copula tail dependence.** Gaussian copulas are known to understate tail dependence
  relative to a t-copula a documented critique from the 2008 CDO literature. A t-copula
  extension is a natural next step.
- **Firm-size proxy for the SME correlation discount.** Real sales/turnover data per borrower
  would replace the "assume smallest SME bracket for all loans" simplification used here.


## References

- Vasicek, O. (2002). *The Distribution of Loan Portfolio Value.*
- Basel Committee on Banking Supervision (2005). *An Explanatory Note on the Basel II IRB Risk
  Weight Functions.*
- Li, D.X. (2000). *On Default Correlation: A Copula Function Approach.*
