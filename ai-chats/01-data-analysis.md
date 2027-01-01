# Filing Issues Analysis CHAT1

**User:** Anonymous  
**Created:** 12/30/2026 14:11:40  
**Updated:** 1/1/2027 14:45:39  
**Exported:** 1/1/2027 14:52:12  
**Link:** [https://chatgpt.com/c/6b34c3c4-34a0-83ee-943b-9312a8b930c0](https://chatgpt.com/c/6b34c3c4-34a0-83ee-943b-9312a8b930c0)  

## Prompt:
12/30/2026, 2:12:01 PM

I have a json file of filings for a made-up indian private limited company. this is for a take home project where I need to tell the company's story on a page and find the problems hidden in the data.

here is the json:

read it and tell me every problem you can find — missing fields, duplicates, unit mismatches, date format issues, filing gaps, late filings, revised numbers, suspicious jumps, chronological errors, director changes, anything else.

for each problem give me: what you found, which filing id it's in, why it matters to a CA or lawyer.

also give me a clean normalized table: financial year → revenue → profit in one unit so I can compare across years.

don't write code yet. just analyze.

[Attachment: filings(1).json]

## Response:
12/30/2026, 2:12:02 PM · gpt-6

> **Reviewing company records**
>
> I’m identifying filing gaps, duplicated or revised submissions, chronology issues, and unusual transaction timing. I’ll compare revenue, losses, share capital, and borrowing records while distinguishing clear inconsistencies from items needing supporting documents.
>
> **Reviewed company records**
>
> 
>
> Worked for 25s

# Forensic analysis: Tarangini Packaging Private Limited

I've reviewed the complete JSON filing history, including the financial figures, filing dates, director events, share allotment and loan records.

There are several interesting inconsistencies here. Some look like ordinary data-quality problems, while others could indicate financial reporting issues, incomplete corporate records or matters requiring legal verification.

**The most important finding\:** the financial data contains a potentially serious unit inconsistency in FY 2023–24, a duplicate filing, a missing financial year, a loan-repayment chronology problem and an unexplained revision of financial statements.

One important distinction: this is a fictional dataset, so I'll distinguish between\:

- **Confirmed data issues\:** directly identifiable from the JSON.
- **Potential compliance issues\:** require supporting documents or statutory due-date verification.
- **Suspicious patterns\:** unusual figures or changes that warrant investigation, but don't independently prove wrongdoing.

---

## 1\. Complete list of identified problems

### A. Duplicate filings and data integrity

**1\. Duplicate filing ID — S1081**

(Confirmed issue)

- Filing ID: `S1081`
- First record: filed `29/10/2019`
- Second record: filed `2019-10-29`
- Both are Accounts filings for FY 2018–19.
- Both report revenue of 214.7 lakhs and profit of 18.2 lakhs.

**Why it matters to a CA or lawyer\:**

The same filing appears twice with identical financial information but different date formats.

This could cause\:

- Duplicate counting in financial analysis.
- Incorrect filing-history records.
- Problems when reconciling records against MCA filing acknowledgements.
- Confusion about whether one entry is an accidental duplicate or a separate filing event.

**Finding\:** These appear to represent the same filing, not two independent submissions.

**2\. Inconsistent date formats — S1081**

(Data-quality issue)

- Filing ID: `S1081`
- One date uses `DD/MM/YYYY`\.
- The other uses `YYYY-MM-DD`\.

Both represent 29 October 2019, but mixed formats create parsing and sorting risks.

**Why it matters\:**

A system might interpret dates incorrectly, particularly when dates have ambiguous day and month values. It also makes automated filing reconciliation less reliable.

**Recommended treatment\:** Standardize all dates to ISO 8601 (`YYYY-MM-DD`\).

**3\. Filing history is not chronologically ordered — S1190**

(Confirmed issue)

- Filing ID: `S1190`
- Form: Loan repaid
- Filing date: `2019-06-30`

This record appears after filings dated 2022 and 2023 in the JSON.

**Why it matters\:**

The original JSON is not chronologically sorted. Any application that assumes the array is already ordered could produce an incorrect company timeline.

This also becomes important when reconstructing loan activity and director changes.

---

### B. Loan and borrowing inconsistencies

**4\. Loan repaid before loan registration — S1190 and S1102**

(High-priority anomaly)

| Filing ID | Event | Date | Amount |
|--------|--------|--------|--------|
| S1190 | Loan repaid | 30 Jun 2019 | ₹1.2 crore |
| S1102 | Loan registered | 20 Jan 2020 | ₹1.2 crore |

Both records mention Sample Bank.

The repayment is dated almost seven months before the loan registration.

**Why it matters to a CA or lawyer\:**

This creates a significant chronology problem.

Possible explanations include\:

- Incorrect filing date.
- Incorrect event date.
- An earlier loan that was repaid but whose original registration is missing.
- A subsequent loan incorrectly linked to the earlier repayment.
- Incorrectly associated loan records.

The identical lender and amount make this worth investigating.

**Documents to verify\:**

- Loan agreement.
- Charge registration and satisfaction records.
- Bank statements.
- Loan ledger.
- Repayment confirmation.

Do not automatically assume that these records refer to the same loan merely because the lender and amount match.

**5\. Missing loan details — S1102 and S1190**

- Filing IDs: `S1102`, `S1190`
- Lender: Sample Bank
- Amount: ₹1.2 crore

The records do not include\:

- Loan account/reference number.
- Loan purpose.
- Interest rate.
- Loan tenure.
- Security or collateral details.
- Charge identification number.
- Outstanding balance.

**Why it matters\:**

A CA would need these details to reconcile borrowing and interest expenses. A lawyer would need them to establish the nature of the security, lender rights and whether the charge was properly recorded and satisfied.

These are missing from this simplified dataset; that does not establish that they were absent from the actual underlying filings.

---

### C. Financial reporting issues

**6\. Major unit inconsistency in FY 2023–24 — S1239**

(Critical anomaly)

- Filing ID: `S1239`
- Financial year: 2023–24
- Unit: `lakhs`
- Revenue: 8.91
- Profit: 0.77

The previous year, FY 2022–23, reports\:

- Revenue: 6.38 crores.
- Profit: 0.54 crores.

Converting FY 2022–23 into lakhs\:

- Revenue: 638 lakhs.
- Profit: 54 lakhs.

Now compare\:

| Metric | FY 2022–23 | FY 2023–24 |
|--------|--------|--------|
| Revenue | 638 lakh | 8.91 lakh |
| Profit | 54 lakh | 0.77 lakh |

This indicates a revenue decline of approximately **98.60%** and a profit decline of approximately **98.57%**\.

However, the FY 2023–24 figures could potentially have been entered in crores while the unit field incorrectly says lakhs.

If the figures were actually crores\:

- Revenue would be ₹891 lakh.
- Profit would be ₹77 lakh.

That would produce a much more plausible growth trajectory.

**Why it matters to a CA or lawyer\:**

An incorrect unit can materially distort\:

- Financial statements.
- Year-on-year comparisons.
- Profitability analysis.
- Tax calculations.
- Investor or lender assessments.
- Representations made to stakeholders.

**Finding\:** This is one of the strongest anomalies in the dataset. The original financial statements must be checked before deciding whether the figures or the unit field are wrong.

**7\. Suspicious financial jump in FY 2024–25 — S1266**

(Requires verification)

- Filing ID: `S1266`
- Financial year: 2024–25
- Revenue: 1124.6 lakhs.
- Profit: 102.3 lakhs.

Compared with FY 2023–24 as literally reported\:

| Metric | FY 2023–24 | FY 2024–25 |
|--------|--------|--------|
| Revenue | 8.91 lakh | 1,124.6 lakh |
| Profit | 0.77 lakh | 102.3 lakh |

This implies\:

- Revenue increased approximately 12,525%.
- Profit increased approximately 13,186%.

Such growth is extremely unusual.

If FY 2023–24 was actually reported in crores, however, the comparison changes significantly\:

- Revenue rises from 891 lakh to 1,124.6 lakh.
- Profit rises from 77 lakh to 102.3 lakh.

That represents approximately 26.2% revenue growth and 32.9% profit growth.

**Why it matters\:**

A CA would investigate whether the business experienced genuine expansion or whether there is a unit/reporting error in the previous year's financial statement.

**8\. Revised financial statements — S1166 and S1171**

(Requires legal verification)

| Filing ID | Filing date | Revenue | Profit |
|--------|--------|--------|--------|
| S1166 | 27 Oct 2022 | 402.9 lakh | 31.5 lakh |
| S1171 | 15 Dec 2022 | 412.9 lakh | 29.8 lakh |

The second filing explicitly contains the note `Revised`\.

Changes\:

- Revenue increased by ₹10 lakh.
- Profit decreased by ₹1.7 lakh.

Percentage changes\:

- Revenue: approximately +2.48%.
- Profit: approximately -5.40%.

**Why it matters\:**

A revision changes the financial picture presented to stakeholders.

The profit reduction despite higher revenue deserves investigation.

A lawyer or CA should verify\:

- Why the original figures were changed.
- Whether the revision was properly authorized.
- Whether the applicable Companies Act requirements were followed.
- Whether the revised financial statements replaced the original filing.
- Whether any tax or other regulatory filings were affected.

A revision is not automatically evidence of misconduct. The legal procedure and reason for revision matter.

**9\. Missing accounts for FY 2020–21**

(Confirmed filing gap)

There are accounts filings for\:

- FY 2018–19 — S1081
- FY 2019–20 — S1129
- FY 2021–22 — S1166 and S1171
- FY 2022–23 — S1204
- FY 2023–24 — S1239
- FY 2024–25 — S1266

But there is no Accounts filing for FY 2020–21.

**Why it matters\:**

This creates a gap in the company's financial history.

A CA would want to establish\:

- Whether the company failed to file its accounts.
- Whether the filing is missing from the dataset.
- Whether an exemption or other applicable explanation exists.
- Whether the financial figures for subsequent years reconcile with the missing period.

The gap also makes it harder to understand the company's financial performance between FY 2019–20 and FY 2021–22.

**10\. Missing annual returns for multiple financial years**

(Potential compliance issue)

Annual returns are present for\:

| Financial year | Filing ID |
|--------|--------|
| 2016–17 | S1015 |
| 2017–18 | S1043 |
| 2022–23 | S1205 |

Annual returns are not present for\:

- FY 2018–19
- FY 2019–20
- FY 2020–21
- FY 2021–22
- FY 2023–24
- FY 2024–25

**Why it matters\:**

Annual returns provide important corporate information, including details about shareholders, directors, shareholding and other company particulars.

A lawyer would investigate possible non-compliance with annual return filing obligations.

A CA would use these records to reconcile changes in shareholders and capital.

Important: these are missing from the supplied JSON, not necessarily proven missing from MCA records.

**11\. FY 2025–26 filings are absent**

(Potential current filing gap)

The dataset ends with FY 2024–25.

As of 30 December 2026, FY 2025–26 has also ended, but neither its Accounts nor Annual return filing is included.

**Why it matters\:**

This could represent an incomplete dataset or potentially outstanding filings.

The actual compliance position depends on the AGM date, applicable filing deadlines, extensions and any other relevant circumstances.

---

### D. Financial performance and suspicious movements

**12\. Significant revenue growth between FY 2016–17 and FY 2017–18**

- Filing IDs: `S1014`, `S1042`
- Revenue increased from ₹18.4 lakh to ₹96.4 lakh.
- Increase: approximately 424%.

Profit also changed from a loss of ₹3.1 lakh to a profit of ₹4.1 lakh.

**Why it matters\:**

This is a substantial turnaround in one financial year.

It is not necessarily suspicious, but a CA would want to understand whether it resulted from\:

- New customers.
- Increased production.
- New contracts.
- Capital investment.
- Changes in accounting or revenue recognition.

**13\. Revenue increased significantly in FY 2018–19**

- Filing IDs: `S1042`, `S1081`
- Revenue increased from ₹96.4 lakh to ₹214.7 lakh.
- Increase: approximately 122.7%.
- Profit increased from ₹4.1 lakh to ₹18.2 lakh.

**Why it matters\:**

The company appears to be experiencing rapid growth.

The change should be reconciled with sales records, production capacity and working capital.

**14\. Revenue and profitability declined in FY 2019–20**

- Filing ID: `S1129`
- Revenue: ₹198.3 lakh.
- Profit: -₹22.6 lakh.

Compared with FY 2018–19\:

- Revenue decreased approximately 7.6%.
- Profit moved from a positive ₹18.2 lakh to a loss of ₹22.6 lakh.

**Why it matters\:**

The company experienced a shift from profitability to losses even though revenue declined relatively moderately.

This could indicate\:

- Higher operating costs.
- Increased borrowing costs.
- Reduced gross margins.
- Exceptional expenses.
- Bad debts or inventory losses.

A CA would investigate the profit-and-loss statement and supporting ledgers.

**15\. Profit margin fluctuates considerably**

Using the reported figures\:

| Financial year | Approx. net profit margin |
|--------|--------|
| 2016–17 | \-16.85% |
| 2017–18 | 4.25% |
| 2018–19 | 8.48% |
| 2019–20 | \-11.40% |
| 2021–22 revised | 7.22% |
| 2022–23 | 8.46% |
| 2023–24 | 8.64%\* |
| 2024–25 | 9.09% |

*The FY 2023–24 margin remains the same if both revenue and profit are affected by the same unit error.*

**Why it matters\:**

The company has experienced losses, recovery and subsequent profitability.

This is useful for understanding the company's business story, but the missing FY 2020–21 and uncertain FY 2023–24 unit prevent a fully reliable trend analysis.

---

### E. Directors and corporate governance

**16\. Director resignation — S1130**

- Filing ID: `S1130`
- Date: 2 December 2020.
- Director: Arvind Rao.
- Event: Director left.

**Why it matters\:**

Arvind Rao was one of the two original directors identified in the incorporation record S1001.

His departure represents an important governance change.

A lawyer would verify\:

- Whether the resignation was properly recorded.
- Whether the required filing was made.
- Whether the board maintained the required minimum number of directors.
- Whether the resignation affected any ongoing agreements or obligations.

**17\. New director appointment — S1131**

- Filing ID: `S1131`
- Date: 2 December 2020.
- Director: Farah Khan.
- Event: Director joined.

**Why it matters\:**

Farah Khan appears to have joined on the same date Arvind Rao left.

This suggests a possible board replacement.

The timeline is\:

1. **11 July 2016 — Incorporation**
   
   Meera Joshi and Arvind Rao are listed as directors.
2. **2 December 2020 — Arvind Rao leaves**
   
   S1130 records his departure.
3. **2 December 2020 — Farah Khan joins**
   
   S1131 records her appointment.

The resulting apparent director composition is Meera Joshi and Farah Khan.

**18\. Missing director particulars**

\- Filing IDs: `S1001`, `S1130`, `S1131`

The records only provide director names.

They do not include\:

- Director Identification Numbers (DINs).
- Effective appointment/resignation dates as separate fields.
- Appointment type.
- Designation.
- Consent or supporting documents.
- Current director status.

**Why it matters\:**

A lawyer cannot reliably establish the complete board history from names and event dates alone.

DINs are particularly useful for identifying directors unambiguously.

**19\. No subsequent director updates**

After December 2020, the dataset contains no further director appointment or resignation records.

**Why it matters\:**

This is not necessarily an error. However, the latest board composition cannot be independently confirmed using this dataset.

A CA or lawyer should reconcile it with the company's latest annual return and MCA master data.

---

### F. Share capital and ownership

**20\. Share allotment without a financial year — S1077**

- Filing ID: `S1077`
- Date: 15 February 2019.
- Shares allotted: 15,000.
- Amount raised: ₹45,00,000.

**Why it matters\:**

The event date is available, but the financial year is not.

This makes financial-year-based reporting and reconciliation more difficult.

The amount raised divided by shares allotted gives\:

$$
₹45,00,000 \div 15,000 = ₹300
$$

The implied allotment consideration is ₹300 per share.

However, the face value and premium are not provided, so the share premium cannot be established.

**21\. Missing share allotment particulars — S1077**

The record does not include\:

- Shareholder/allottee names.
- Share class.
- Face value.
- Premium per share.
- Payment details.
- Post-allotment shareholding.
- Authorised and paid-up capital after allotment.

**Why it matters\:**

These details are important for verifying the company's capital structure and ownership.

A lawyer would examine the relevant allotment resolutions and statutory filings. A CA would reconcile the proceeds with the books of account and bank statements.

**22\. Shareholder count increased from 2 to 5**

\- Filing IDs: `S1015`, `S1043`, `S1205`

| Financial year | Shareholders |
|--------|--------|
| 2016–17 | 2 |
| 2017–18 | 2 |
| 2022–23 | 5 |

The number of shareholders increased by 150%.

**Why it matters\:**

This is an important ownership change, but the JSON does not explain when or how the additional shareholders entered.

The allotment record S1077 could be relevant, but it does not identify the recipients.

A lawyer would investigate the share register and transfer/allotment documents.

**23\. Initial capital versus subsequent fundraising**

- Filing ID: `S1001`\: initial capital ₹1,00,000.
- Filing ID: `S1077`\: ₹45,00,000 raised.

The subsequent allotment amount is 45 times the initial capital.

**Why it matters\:**

This is a major capital event.

It warrants verification of the company's capital structure before and after allotment, including whether the allotment was correctly authorized and recorded.

Note that ₹45 lakh raised does not automatically mean paid-up share capital increased by ₹45 lakh. The face value and premium need to be separated.

---

### G. Missing information and structural issues

**24\. Missing financial-year values in event-based filings**

The following records have `financial_year: null`\:

| Filing ID | Filing type |
|--------|--------|
| S1001 | Incorporation |
| S1077 | Share allotment |
| S1102 | Loan registered |
| S1130 | Director left |
| S1131 | Director joined |
| S1190 | Loan repaid |

**Why it matters\:**

For incorporation and event-based filings, a missing financial year may be perfectly reasonable.

However, assigning an event financial year can improve analytical grouping and reporting. It should be calculated from the event date rather than guessed.

**25\. Annual returns lack detailed ownership information**

\- Filing IDs: `S1015`, `S1043`, `S1205`

Only shareholder counts are available.

There is no\:

- Shareholder identity.
- Number of shares held.
- Percentage ownership.
- Share transfer information.
- Share-class breakdown.

**Why it matters\:**

A shareholder count alone cannot establish beneficial ownership, voting control or changes in ownership percentages.

**26\. Missing supporting-document references**

The dataset has no links or references to\:

- Filed financial statements.
- Auditor reports.
- Board reports.
- Annual return attachments.
- Filing acknowledgement numbers.
- Resolutions.
- Loan agreements.

**Why it matters\:**

A CA or lawyer cannot verify the reported information against primary documents.

This is particularly important for the revised accounts, loan chronology and share allotment.

**27\. No auditor information**

None of the accounts records identify the auditor or audit opinion.

**Why it matters\:**

The auditor's report can reveal qualifications, emphasis-of-matter paragraphs, going-concern concerns and other important observations.

The absence of this information in the JSON does not establish that the company failed to appoint an auditor or obtain an audit.

**28\. No explicit filing status**

The records do not indicate whether a filing was\:

- Accepted.
- Approved.
- Resubmitted.
- Rejected.
- Withdrawn.
- Superseded.

**Why it matters\:**

A filing appearing in a dataset does not necessarily prove that it was successfully accepted by the relevant authority.

---

## 2\. Filing gaps and late-filing assessment

This distinction is important for your project: a missing record is not automatically a late filing, and a late filing cannot be established merely by looking at its date without knowing the applicable statutory deadline.

| Financial year | Accounts | Annual return | Observation |
|--------|--------|--------|--------|
| 2016–17 | Present | Present | No apparent gap |
| 2017–18 | Present | Present | No apparent gap |
| 2018–19 | Present (duplicate) | Missing | Annual return gap |
| 2019–20 | Present | Missing | Annual return gap |
| 2020–21 | Missing | Missing | Major filing gap |
| 2021–22 | Present (revised) | Missing | Annual return gap |
| 2022–23 | Present | Present | No apparent gap |
| 2023–24 | Present | Missing | Annual return gap |
| 2024–25 | Present | Missing | Annual return gap |
| 2025–26 | Missing | Missing | Not present in dataset |

### Potentially late filings

| Filing ID | Filing date | Financial year | Assessment |
|--------|--------|--------|--------|
| S1129 | 12 Jan 2021 | 2019–20 | Requires deadline verification |
| S1171 | 15 Dec 2022 | 2021–22 | Revised filing; check applicable process |
| S1266 | 30 Oct 2025 | 2024–25 | Requires AGM date and deadline verification |

For Indian companies, financial statements are generally filed within 30 days of the AGM, and annual returns within 60 days of the AGM, subject to applicable statutory provisions and extensions.

Therefore, the AGM date and any applicable MCA extensions are necessary to conclude whether a particular filing was late.

I would not label any of these as definitively late based on the JSON alone.

## 3\. Clean normalized financial table

I've converted every reported financial figure into **INR lakhs**\.

Conversion rules\:

- Rupees ÷ 100,000 = lakhs.
- Crores × 100 = lakhs.
- Lakhs remain unchanged.

For FY 2021–22, I've used the revised figures as the primary values while preserving the original figures in the notes.

All amounts below are INR lakhs.

| Financial year | Revenue | Profit | Source |
|--------|--------|--------|--------|
| 2016–17 | 18.40 | \-3.10 | S1014 |
| 2017–18 | 96.40 | 4.10 | S1042 |
| 2018–19 | 214.70 | 18.20 | S1081 |
| 2019–20 | 198.30 | \-22.60 | S1129 |
| 2020–21 | — | — | Missing |
| 2021–22 | 412.90 | 29.80 | S1171 (Revised) |
| 2022–23 | 638.00 | 54.00 | S1204 |
| 2023–24 | 8.91 | 0.77 | S1239 |
| 2024–25 | 1,124.60 | 102.30 | S1266 |
| 2025–26 | — | — | Missing |

**Important financial notes\:**

1. FY 2016–17 revenue was originally ₹18,40,000 and profit was -₹3,10,000. Both have been converted correctly.
2. FY 2021–22 originally reported revenue of 402.9 lakh and profit of 31.5 lakh in S1166. S1171 subsequently revised these to 412.9 lakh and 29.8 lakh.
3. FY 2022–23 reported 6.38 crores revenue and 0.54 crores profit. Both are converted into lakhs.
4. FY 2023–24 is retained exactly as reported, not silently corrected.

### Alternative FY 2023–24 interpretation

If S1239 accidentally used crores instead of lakhs, the normalized values would be\:

**Potential corrected interpretation**

Revenue

# 891.00

INR lakhs

Profit

# 77.00

INR lakhs

This is a hypothesis for investigation, not an established correction.

## 4\. What the company's story looks like

The filings suggest an interesting business journey.

1. **2016–17: Establishment**
   
   Tarangini Packaging Private Limited is incorporated with Meera Joshi and Arvind Rao as its initial directors. It starts with ₹1 lakh in capital and reports an initial loss.
2. **2017–19: Rapid expansion**
   
   Revenue grows from ₹18.4 lakh to ₹214.7 lakh. Profitability improves, and the company raises ₹45 lakh through a share allotment in February 2019.
3. **2019–20: Financial difficulties**
   
   Revenue decreases and the company reports a loss of ₹22.6 lakh. There is also an unusual loan repayment record dated before the corresponding loan registration.
4. **2020–21: Management transition and missing financial data**
   
   Arvind Rao leaves and Farah Khan joins on the same date. Financial accounts for FY 2020–21 are missing.
5. **2021–23: Recovery**
   
   The company reports positive profits again. Its FY 2021–22 accounts are revised, and FY 2022–23 revenue reaches ₹638 lakh.
6. **2023–25: Apparent major growth**
   
   FY 2023–24 contains a potentially incorrect unit. The following year's revenue reaches ₹1,124.6 lakh. If the earlier unit is wrong, the company's growth trajectory looks considerably more consistent.

## 5\. Priority ranking for your investigation page

If you're building a forensic company-analysis page, I would prioritize the findings like this\:

| Priority | Finding | Filing IDs |
|--------|--------|--------|
| Critical | Loan repaid before registration | S1190, S1102 |
| Critical | Possible financial unit mismatch | S1239 |
| High | Revised financial figures | S1166, S1171 |
| High | Missing FY 2020–21 accounts | Missing record |
| High | Multiple missing annual returns | Missing records |
| High | Suspicious FY 2024–25 growth | S1266 |
| Medium | Duplicate filing | S1081 |
| Medium | Shareholder increase without details | S1015, S1043, S1205 |
| Medium | Incomplete share allotment information | S1077 |
| Medium | Director transition | S1130, S1131 |
| Low | Inconsistent date formatting | S1081 |
| Low | Missing supporting-document references | Multiple |

## 6\. What I would display on the actual company-analysis page

For a take-home project, I would build the page around five sections\:

1. **Company overview\:** Incorporation, original directors, capital and major corporate events.
2. **Financial health\:** Revenue and profit charts using the normalized figures, with the FY 2023–24 anomaly visibly marked.
3. **Filing compliance\:** Missing annual returns, missing accounts, duplicate submissions and potential delays.
4. **Corporate governance\:** Director changes, share allotments and shareholder-count changes.
5. **Red flags\:** Loan chronology, revised accounts, unit mismatch and suspicious financial movements.

### My strongest recommendation

Don't just display a list of errors. Show how different records connect.

For example\:

- S1102 and S1190 should be connected as a loan chronology investigation.
- S1166 and S1171 should be connected as an original-versus-revised financial filing.
- S1204, S1239 and S1266 should be connected as a financial anomaly investigation.
- S1001, S1130 and S1131 should be connected as a director-history timeline.

That makes the page tell a company's story rather than simply act as a JSON validator.

**Final assessment\:** The dataset contains enough interconnected anomalies to build a compelling forensic company profile. The most valuable findings are the loan chronology contradiction, the potential FY 2023–24 unit error, the revised accounts and the missing compliance records.

*Source: Complete supplied fictional company filing dataset.* fileciteturn0file0

No code has been written, and no missing figures have been silently filled in.

## Prompt:
12/30/2026, 2:13:46 PM

Good catch on the loan chronology and the FY 2023-24 unit issue — those are the two biggest. I want to push back on three things before we move on:

1. LATE FILINGS: you said you wouldn't label any as definitively late without the AGM date. For this project I'm using a fixed rule: accounts are due October 31 of the following year (standard Indian companies rule). Under that rule, list every accounts filing submitted after October 31 of the following year. Give me: FY, filed date, days late.

2. FY 2024-25 AS SUSPICIOUS: you flagged S1266 as a suspicious jump (12,525% growth). But you also wrote that if FY 2023-24 is a unit error (i.e. was actually in crores), then FY 2024-25 growth is a normal 26%. So the anomaly is on FY 2023-24, not FY 2024-25. FY 2024-25 is just recovery. Please confirm — if FY 2023-24 is the wrong year, don't flag FY 2024-25 separately. The suspicious flag should sit on the anomaly year, not the recovery year.

3. FY 2025-26 MISSING: I'm not counting this as a data problem — the dataset ends at FY 2024-25 by design. Remove it from the problem list.

Redo the problem list with these three corrections. Keep the rest as it was.

## Response:
12/30/2026, 2:13:48 PM · gpt-6

Agreed. Your corrections make the analysis more logically consistent. In particular, **FY 2023–24 should carry the suspicious financial anomaly flag, while FY 2024–25 should be treated as recovery**, assuming the unit error hypothesis is correct.

Here is the revised analysis.

# 1\. Late accounts filings

Using your fixed rule\:

**Deadline = 31 October of the following year.**

I checked every Accounts filing against that deadline.

(2 late submissions)

| Filing ID | Financial year | Due date | Filed date | Days late |
|--------|--------|--------|--------|--------|
| S1129 | 2019–20 | 31 Oct 2020 | 12 Jan 2021 | 73 |
| S1171 | 2021–22 | 31 Oct 2022 | 15 Dec 2022 | 45 |

Other accounts filings\:

| Filing ID | Financial year | Filed date | Result |
|--------|--------|--------|--------|
| S1014 | 2016–17 | 28 Oct 2017 | On time |
| S1042 | 2017–18 | 30 Oct 2018 | On time |
| S1081 | 2018–19 | 29 Oct 2019 | On time |
| S1081 | 2018–19 | 29 Oct 2019 | Duplicate |
| S1166 | 2021–22 | 27 Oct 2022 | On time |
| S1204 | 2022–23 | 29 Oct 2023 | On time |
| S1239 | 2023–24 | 30 Oct 2024 | On time |
| S1266 | 2024–25 | 30 Oct 2025 | On time |

Note: S1171 is a revised submission. Its original filing, S1166, was on time. The revised submission was 45 days after your specified deadline.

# 2\. Corrected financial anomaly

(Correction accepted)

The suspicious flag belongs to **FY 2023–24 (S1239)**, not FY 2024–25.

| Financial year | Revenue (₹ lakh) | Profit (₹ lakh) | Interpretation |
|--------|--------|--------|--------|
| 2022–23 | 638 | 54 | Reported |
| 2023–24 | 8.91 | 0.77 | Suspected unit error |
| 2024–25 | 1,124.6 | 102.3 | Recovery, conditional on unit correction |

If S1239 was actually reported in crores\:

- FY 2023–24 revenue = ₹891 lakh.
- FY 2023–24 profit = ₹77 lakh.
- FY 2024–25 revenue growth = 26.22%.
- FY 2024–25 profit growth = 32.86%.

**Revised interpretation\:**

- S1239: Suspicious unit inconsistency and apparent financial collapse.
- S1266: Subsequent recovery and growth, not an independent suspicious jump.

I'll remove the separate suspicious-growth flag from S1266.

# 3\. FY 2025–26 missing filing

(Removed)

Agreed. Since the dataset intentionally ends at FY 2024–25, FY 2025–26 should not be considered a missing-data problem.

It is removed from\:

- Filing-gap analysis.
- Problem list.
- Compliance warnings.
- Company-story narrative.

# 4\. Revised complete problem list

The remaining findings are\:

| No. | Problem | Filing ID(s) | Priority |
|--------|--------|--------|--------|
| 1 | Loan repayment precedes loan registration | S1190, S1102 | Critical |
| 2 | Possible unit mismatch in FY 2023–24 | S1239 | Critical |
| 3 | Revised financial figures | S1166, S1171 | High |
| 4 | Missing FY 2020–21 accounts | Missing record | High |
| 5 | Missing annual returns for six financial years | Missing records | High |
| 6 | FY 2019–20 accounts filed 73 days late | S1129 | High |
| 7 | FY 2021–22 revised accounts filed 45 days after deadline | S1171 | High |
| 8 | Duplicate filing ID and duplicate financial record | S1081 | Medium |
| 9 | Inconsistent date formats | S1081 | Medium |
| 10 | Filing history not chronologically ordered | S1190 | Medium |
| 11 | Missing loan particulars | S1102, S1190 | Medium |
| 12 | Significant early revenue growth | S1014, S1042 | Medium |
| 13 | Revenue growth in FY 2018–19 | S1042, S1081 | Medium |
| 14 | Revenue decline and loss in FY 2019–20 | S1129 | Medium |
| 15 | Fluctuating profit margins | Multiple | Medium |
| 16 | Director resignation | S1130 | Medium |
| 17 | Director appointment | S1131 | Medium |
| 18 | Missing director particulars | S1001, S1130, S1131 | Medium |
| 19 | No subsequent director updates | Multiple | Medium |
| 20 | Share allotment missing financial year | S1077 | Medium |
| 21 | Missing share allotment particulars | S1077 | Medium |
| 22 | Shareholder count increased from 2 to 5 | S1015, S1043, S1205 | Medium |
| 23 | Significant capital increase | S1001, S1077 | Medium |
| 24 | Missing financial-year values in event-based filings | Multiple | Low |
| 25 | Incomplete shareholder ownership information | S1015, S1043, S1205 | Medium |
| 26 | Missing supporting-document references | Multiple | Medium |
| 27 | Missing auditor information | Accounts filings | Medium |
| 28 | Missing explicit filing status | Multiple | Medium |

*The six missing annual returns are FY 2018–19, 2019–20, 2020–21, 2021–22, 2023–24 and 2024–25.*

## 5\. Final changes to the company's story

The corrected narrative should be\:

1. **2016–2019\:** Establishment, rapid revenue growth and capital raising.
2. **2019–2020\:** Financial decline, losses and an unusual loan chronology.
3. **2020–2021\:** Director transition and missing financial accounts.
4. **2021–2023\:** Financial recovery and revised accounts.
5. **2023–2024\:** Suspected financial unit inconsistency, potentially masking continued growth.
6. **2024–2025\:** Recovery and further growth, assuming the FY 2023–24 unit correction is validated.

**One important implementation detail\:** Keep the original reported figures untouched in your underlying data. Store the suspected corrected figures separately as an analytical hypothesis. That way, your page can show both the original evidence and your interpretation without presenting an assumption as fact.

This is the corrected baseline for moving forward.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)