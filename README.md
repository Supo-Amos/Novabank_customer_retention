# NovaBank: Predictive Retention at Scale

**Authors:** Tarek Kurdie, Matilda, Olasupo Ojo

Analytics Methods and Frameworks project. A predictive framework that decides **which customers a bank should contact proactively with a retention offer**, balancing value, fairness and explainability.

## The approach in brief
- **Two models** for every customer, using only information available before contact:
  - **Churn risk:** probability of leaving within 12 months. The dataset has no churn field, so the label is **synthetic**, generated from real customer fields with documented rules and random noise (notebook § 2.4).
  - **Offer acceptance:** probability of accepting a retention offer, learned from **real** campaign outcomes.
- **Decision rule:** rank customers by expected value, **EV = P(churn) × P(accept) × €100 − €15**, and contact the top of the list.
- **Key finding:** only 1.2% of customers would both leave *and* accept an offer, so **€15 phone outreach cannot pay back** at any cut-off. Contacting pays back at **≈ €3 or less per contact** or a customer value of **≈ €400+**.
- **Recommendation:** don't scale phone outreach; run a **3-month controlled pilot through a low-cost digital channel** for customers with positive expected value (≈ 7.5%, +€55 per 1,000 customers in the test data), with a no-contact control group to measure real retention. Finance to confirm customer value before any phone programme.

## Results (test set, chosen models)
| Target | Model | Precision in top 20% | Random | Lift |
|---|---|---|---|---|
| Churn (synthetic) | Logistic regression | 25.8% | 15.3% | 1.7× |
| Acceptance (real) | Gradient-boosted trees, calibrated | 36.5% | 11.3% | 3.2× |

## Notebook structure
| Section | Content |
|---|---|
| Tools & environment | Language, IDE, AI copilot, library versions |
| 1. Problem framing | Brief, analytics problem, KPIs, economics, policy |
| 2. Data readiness | Profile, cleaning, synthetic churn label, data dictionary, train/test split |
| 3. Models | Baseline vs. improved for both targets, diagnostics |
| 4. Decision framework | Cut-off and break-even, false positive / negative trade-off, 12 scenarios, interest-rate shock, test on later data, assumptions playground, explainability, fairness, decision rules, pilot plan, risks |
| 5. Quality check | 22 automatic checks (leakage, split, calibration, determinism, robustness), brief and rubric checklist, notes on method |
| Appendix | AI usage log |

## Run it in your browser
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Supo-Amos/Novabank_customer_retention/blob/main/NovaBank_Retention.ipynb)

Click the badge, then **Runtime → Run all** (about 5–10 minutes). The notebook downloads the data from this repository automatically. Section 4.4b has an **assumptions playground**: sliders for customer value, contact cost, incentive, acceptance and capacity that update the decision instantly. Colab's library versions may differ slightly from those pinned here, so figures can vary marginally.

## How to reproduce
```bash
git clone https://github.com/Supo-Amos/Novabank_customer_retention.git
cd Novabank_customer_retention
python -m pip install -r requirements.txt
jupyter nbconvert --to notebook --execute NovaBank_Retention.ipynb --output NovaBank_Retention_run.ipynb
```
Or open `NovaBank_Retention.ipynb` in Jupyter / VS Code and choose **Restart & Run All**. Python 3.12 was used. All random steps use fixed seeds, so results reproduce exactly.

## Data
UCI Bank Marketing dataset (`bank-additional/bank-additional-full.csv`, 41,188 rows, May 2008 – Nov 2010), licensed CC BY 4.0. Included here unchanged with its original documentation (`bank-additional-names.txt`).

> S. Moro, P. Cortez and P. Rita. *A Data-Driven Approach to Predict the Success of Bank Telemarketing.* Decision Support Systems, 62:22–31, 2014. doi:10.1016/j.dss.2014.03.001

NovaBank is a fictional company. The churn label is simulated, and its assumptions and limitations are documented in the notebook.

## AI usage
Developed with the help of **Claude (Anthropic) via Claude Code** in VS Code. Every AI contribution and every human decision is logged in the notebook's *Appendix: AI usage log*.
