# Does Electronic Invoicing Reduce Supplier Payment Delays?

### A quantitative research proposal on Straight-Through Processing (STP) enablers in the UK pharmaceutical sector, 2017–2026

This research proposal and pitch bring together my background in **Accounts Payable process improvement** and **business analytics**. It asks whether large UK pharmaceutical companies that offer **e-invoicing** pay their suppliers faster and less often late, using official government data.

> Final research proposal for the *Business Analytics Research Methods* module, Postgraduate Diploma in Business Analytics, Atlantic Technological University (ATU), 2026.

![Research pitch, problem and questions](images/slide_2.png)

## Why it matters

- The UK Government estimates that **late payment costs the economy £11 billion a year**.
- In 2025, large UK businesses took a median of **32 days** to pay their suppliers. Manufacturing was the slowest sector, at **45 days**, with 21% of invoices paid late.
- Large businesses name **administrative errors** as a key cause. This points to process failure rather than deliberate delay, which is exactly the problem STP and e-invoicing are meant to solve.
- Earlier research treats manufacturing as one category and finds no clear effect of e-invoicing. I found **no sector-specific evidence for pharmaceuticals**, and this proposal targets that gap.

## Research design

| | |
|---|---|
| **Primary question** | To what extent is offering e-invoicing associated with shorter payment times and fewer late payments among large UK pharmaceutical companies (2017–2026)? |
| **Hypotheses** | H1: companies offering e-invoicing have a shorter average time to pay. H2: they have a lower share of invoices paid late. |
| **Approach** | Quantitative, deductive, positivist. Secondary analysis of a longitudinal panel of half-yearly company reports. |
| **Data** | UK *Payment Practices and Performance Reporting* dataset (Department for Business and Trade), linked to Companies House SIC codes 21100, 21200 and 46460. All other manufacturers form the comparison group. |
| **Variables** | Outcomes: average days to pay and % of invoices not paid within agreed terms. Explanatory: e-invoicing offered (yes/no). Controls: supply chain finance, payment-code membership, payment terms, year. |

## Analysis plan

1. **Data preparation** (Python, pandas): merge the reporting data with Companies House by company number, filter the pharmaceutical SIC codes, remove duplicates and invalid periods, and log every step.
2. **Exploratory analysis**: medians, distributions and half-yearly trends, comparing pharma with other manufacturers.
3. **Group comparison**: Welch's t-test, or Mann–Whitney U if the Shapiro–Wilk test shows non-normal data, with effect sizes.
4. **Regression**: OLS with year fixed effects and standard errors clustered by company (statsmodels).
5. **Robustness checks**: re-run the tests before and after the 2024 rule changes, and without wholesalers.
6. **Communication**: a Power BI dashboard and practical recommendations for Accounts Payable teams.

![Methodology](images/slide_4.png)

## Ethics and data protection

The study uses fully public, open-licence data only, with no human participants. Director names are deleted (data minimisation), and the results are reported at sector level only.

## Files

```
├── docs/Research_Proposal.pdf   # full proposal: context, aims, methodology, data access, ethics, references
├── docs/Research_Pitch.pdf      # 6-slide research pitch
└── images/                      # selected slides
```

## Skills shown

Research design and methodology · formulating hypotheses · secondary data strategy (UK government open data) · statistical test selection · regression planning · research ethics and GDPR · Accounts Payable / procure-to-pay domain knowledge · presenting to an academic panel

---
**Author:** Hebert Frangiotti, Business & Data Analyst, Cork, Ireland
