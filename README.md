# Motor Claims Leakage Intelligence

**A synthetic data science case study on financial controls, supplier cost intelligence, workflow integrity and claims exception prediction in motor insurance.**

## Overview

Motor claims leakage can arise when financial transactions, repair costs and operational workflows are not adequately reconciled. Identifying these issues requires more than a single anomaly-detection model: it requires connecting claims, assessments, approvals, invoices, payments, suppliers and workflow records into a coherent view of claims activity.

This project develops a claims leakage intelligence framework using a purpose-built synthetic motor insurance dataset modelled around Kenyan operating context and financial values in Kenyan shillings (KES).

The analysis combines:

- Claims financial reconciliation and approval controls.
- Duplicate invoice identification.
- Supplier cost benchmarking.
- Workflow audit-trail completeness checks.
- Supplementary assessment analysis.
- Initial-assessment and pre-invoice exception prediction.
- A consolidated claim-level exception register.

The objective is to demonstrate how relational data analysis, business rules and predictive modelling can support claims oversight, prioritise investigations and improve financial control visibility.

> **Important:** All data is synthetic. The results demonstrate analytical methods and controlled scenarios, not actual insurer performance, market prevalence, observed losses or verified industry benchmarks.

## Headline findings

The analysis produced several distinct control and monitoring signals across a synthetic portfolio of 12,000 motor claims.

| Analytical area | Finding | Interpretation |
|---|---:|---|
| Invoice reconciliation | **KES 43.14m** across 537 claims | Invoice amounts exceeded recorded approvals by more than KES 5,000, with no pending approval recorded. |
| Duplicate invoices | **KES 80.51m** across 227 records | Potential duplicate-billed value identified; none of the duplicate invoice records had associated payments. |
| Supplier benchmarking | **KES 547.30m** associated expenditure | Expenditure associated with supplier transactions flagged by the peer-cost screening rule. This is not estimated excess cost or loss. |
| Workflow integrity | **300 claims** | Approval-recording events were absent from the workflow event history despite approval records existing in the approvals table. |
| Supplementary assessments | **2,983 claims (24.9%)** | Claims with supplementary assessment activity, representing a distinct monitoring dimension. |

These figures represent separate analytical views and should not be added together as a single leakage estimate. Some claims appear in more than one control category.

## Business application

The framework is intended to support several practical claims-management activities:

- **Financial control:** Identify differences between assessed, approved, invoiced and paid amounts, and prioritise cases requiring approval reconciliation.
- **Duplicate-payment prevention:** Identify duplicate invoice records before payment and strengthen invoice-level controls.
- **Supplier oversight:** Detect repair-cost patterns that differ materially from comparable supplier groups and prioritise review.
- **Workflow assurance:** Reconcile operational event histories against underlying approval and claims records to identify incomplete audit trails.
- **Claims triage:** Use predictive signals to help prioritise claims for review, while retaining human investigation and existing approval controls.

The analytical outputs are decision-support signals. They do not independently establish fraud, misconduct, inappropriate repair costs or financial loss.

## Analytical approach

### 1. Data integration and exploration

The synthetic dataset contains 14 relational source tables:

- Claims and policies
- Policyholders and vehicles
- Assessments and approvals
- Invoices and invoice lines
- Payments and recoveries
- Repairers and work orders
- Workflow events and exception reviews

Six analysis-ready data marts support the principal analytical work:

- Claim exception register
- Claim financial reconciliation
- Supplementary activity by repairer
- Supplier line costs
- Supplier peer benchmark
- Workflow compliance

The analysis uses claim-level and transaction-level joins, aggregation, validation checks and temporal feature construction to establish consistent analytical populations.

### 2. Financial reconciliation and control rules

Claim financial values are reconciled across assessments, approvals, invoices and payments.

Control scenarios include:

- Invoice amounts exceeding recorded approval limits.
- Payments exceeding approved amounts while approval remains pending.
- Duplicate invoice references.
- Differences between underlying approval records and workflow event histories.

Thresholds are applied to distinguish material exceptions from minor residual differences. The principal invoice-over-approval control uses a KES 5,000 threshold where no pending approval is recorded.

### 3. Supplier cost intelligence

Supplier costs are evaluated using comparable repair-item groups, with peer comparisons structured by county and repair-item code.

The benchmark compares a supplier's median unit cost against a leave-one-out peer median derived from other suppliers' median costs. A minimum of three distinct claims is required for a supplier peer group to qualify.

A cost index of 1.50 is used as the principal screening threshold in the analysis.

At this threshold, 552 supplier peer groups and 2,814 transactions were flagged, representing 2,329 claims and KES 547.30m in associated expenditure.

This is a screening measure, not an estimate of excess expenditure. Differences can reflect legitimate variation, data limitations or insufficient comparability and require contextual review.

### 4. Workflow integrity

Workflow events are reconciled against underlying operational records to identify missing or incomplete process events.

The analysis identified 300 claims with an absent approval-recording event, although corresponding approval records existed in the approvals table.

This is an audit-trail completeness finding. It does not establish that approval was bypassed or that the underlying claims were unauthorised.

### 5. Supplementary assessment analysis

Supplementary assessment activity is examined at portfolio and repairer level.

The analysis considers both the frequency of supplementary assessments and supplementary assessed expenditure per affected claim. Repairers exceeding the portfolio's 90th-percentile thresholds on both dimensions are identified for further review.

This is a monitoring approach rather than a conclusion that supplementary activity is inappropriate.

### 6. Predictive modelling

Two modelling stages are developed:

**Initial-assessment prediction**

Uses information available at the initial assessment stage to evaluate whether early claim information can help identify claims associated with later exceptions.

**Pre-invoice exception prediction**

Uses information available before the first invoice to evaluate whether claims can be prioritised for review before invoice processing.

Temporal restrictions are applied to prevent information recorded at or after the first invoice from entering the pre-invoice feature set. Claims with same-day approval and invoice dates are excluded where date-only records cannot establish the ordering of events.

The models are evaluated using chronological holdout data and cross-validation. Predictive performance is assessed using ROC-AUC, precision-recall AUC, precision, recall and F1-score.

## Model performance

The final pre-invoice model produced the following chronological holdout results:

| Metric | Result |
|---|---:|
| Accuracy | 53.61% |
| Precision | 4.87% |
| Recall | 51.19% |
| F1-score | 0.0889 |
| ROC-AUC | 0.5445 |
| PR-AUC | 0.0549 |

The test population contained 5,697 claims, including 252 actual positive cases. The model identified 129 of those positive cases, while also flagging 2,520 negative cases.

Cross-validation produced a mean ROC-AUC of 0.55 (±0.02) and mean recall of 0.50 (±0.04).

These results indicate modest discrimination and a substantial false-positive review burden. The model is therefore better interpreted as an exploratory prioritisation signal than as a standalone claims decision system.

The rule-based controls and predictive models serve different purposes: control rules are evaluated against deliberately constructed synthetic scenarios, while predictive models are evaluated on chronological holdout data. Their performance should not be interpreted as directly comparable.

## Technology

- **Python 3.11+**
- **Pandas and NumPy** — data preparation, integration and analysis
- **Scikit-learn** — predictive modelling and evaluation
- **Matplotlib and Seaborn** — visualisation
- **JupyterLab** — exploratory and analytical workflow
- **uv** — Python project and dependency management

## Repository structure

```text
claims_leakage/
├── notebooks/
│   └── 01_dataset_understanding.ipynb
├── .gitignore
├── .python-version
├── pyproject.toml
└── uv.lock
```

The notebook contains the integrated analytical workflow, including data exploration, reconciliation, control testing, supplier benchmarking, workflow analysis, supplementary activity and predictive modelling.

## Reproducing the analysis

Clone the repository:

```bash
git clone https://github.com/Blazins/claims_leakage.git
cd claims_leakage
```

Install dependencies using `uv`:

```bash
uv sync
```

Launch JupyterLab:

```bash
uv run jupyter lab
```

Open `notebooks/01_dataset_understanding.ipynb` and execute the notebook.

**Dataset availability:** The synthetic dataset is maintained separately from the public repository at present. The notebook requires the corresponding source tables and analysis-ready data files. Dataset access and the expected local data paths must be configured before running the full workflow.

## Data integrity and validation

The synthetic data generation process includes controlled scenarios to test whether the analytical controls identify known conditions.

Validation checks include:

- Invoice-line totals reconciled to invoice headers.
- Payments reconciled to invoice values.
- Duplicate invoice references checked against payment records.
- Supplier anomaly scenarios checked against planted benchmark differences.
- Workflow event omissions checked against underlying approval records.
- Policy and claim relationships checked for consistency.

Perfect detection on deliberately constructed control scenarios demonstrates that the corresponding rules identify those scenarios as designed. It does not establish equivalent performance on real-world claims data.

## Limitations

This project is a methodological demonstration, not a production claims leakage system.

- The dataset is synthetic and does not represent actual insurer transactions or market prevalence.
- Supplier cost benchmarks are based on synthetic peer groups and are not market-derived repair-price estimates.
- Elevated supplier costs do not independently establish overcharging or inappropriate expenditure.
- Workflow event omissions indicate audit-trail incompleteness, not necessarily process bypass.
- Predictive models show limited discriminatory power and would require further development and validation before operational use.
- The dataset represents closed claims and does not model open-claim reserves, outstanding inventory or IBNR.
- Findings should be interpreted within the scope and assumptions of the synthetic data.

## Context and inspiration

The project uses general motor insurance operating concepts and a Kenyan insurance context for its synthetic design. It is independently developed and is not affiliated with, commissioned by or based on confidential data from any insurer.


These materials provide contextual background only; they are not sources for the synthetic dataset or its analytical results.

## Author

**Mike Wambugu**
Data Science | Analytics | Python | SQL

- GitHub: [@Blazins](https://github.com/Blazins)
