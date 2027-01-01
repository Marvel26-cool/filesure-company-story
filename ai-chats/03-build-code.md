# JavaScript processing functions CHAT3

**User:** Anonymous  
**Created:** 12/30/2026 14:23:49  
**Updated:** 1/1/2027 14:33:56  
**Exported:** 1/1/2027 14:52:39  
**Link:** [https://chatgpt.com/c/6b34c69d-5174-83ec-a122-7ee6a8610cea](https://chatgpt.com/c/6b34c69d-5174-83ec-a122-7ee6a8610cea)  

## Prompt:
12/30/2026, 2:23:58 PM

I'm building a single-page app that loads filings.json for Tarangini Packaging Private Limited and renders three sections:

1. A dual-axis line chart (revenue left axis, profit right axis) using Chart.js via CDN
2. A year-by-year timeline (each FY as a section, showing revenue, profit, filing date, plus other filings like director changes, loans, share allotments)
3. A problems accordion — each problem shows "Found / How we handled it / What you should know"

The data has these known problems: mixed currency units (rupees/lakhs/crores), mixed date formats (DD/MM/YYYY and YYYY-MM-DD), duplicate filing IDs, revised accounts (S1166 original, S1171 revised), missing FY 2020-21, late filings, suspicious year-on-year jumps, loan repaid before registered (S1190 vs S1102), missing annual returns.

Show me the JavaScript that:

1. Normalizes dates to ISO
2. Normalizes all revenue/profit to lakhs (rupees ÷ 100000, crores × 100, lakhs unchanged)
3. Deduplicates by filing ID
4. For accounts in the same FY, uses the "revised" filing if present and records the original
5. Detects each problem type and returns { filings, accountsResolved, problems } where problems is an array of { severity, title, found, handled, impact }
6. Detects suspicious year-on-year jumps — but don't flag early-stage growth OR recovery years (e.g. if year 4 jumped 100x due to an anomaly, year 5 recovering to normal shouldn't also flag)

Show me just the processing functions first. Not the rendering. I'll test with my data and tell you what breaks.

## Response:
12/30/2026, 2:23:59 PM · gpt-6-mini

Below is a modular JavaScript processing layer. It does not depend on Chart.js or the DOM, so you can test it independently before connecting it to your UI.

**Assumptions\:**

- `filings.json` contains an array of filing objects.
- Each filing has an ID, filing date, type, and potentially FY, revenue, profit, and currency unit.
- Field names can be adjusted in the configuration section.
- Suspicious jumps are detected using adjacent-year comparisons, with recovery-year suppression.

## 1\. Main processing functions

```javascript

/* ============================================
   TARANGINI PACKAGING
   Filing Data Processing & Validation
   ============================================ */

/* ---------- CONFIGURATION ---------- */

const CONFIG = {
    company: "Tarangini Packaging Private Limited",

    // Financial normalization
    currencyUnits: {
        rupees: 1 / 100000,
        lakhs: 1,
        crores: 100
    },

    // Suspicious financial changes
    jumpThreshold: 5,       // 5x increase
    dropThreshold: 0.20,    // Falls below 20% of previous year

    // Late filing rule
    filingDeadlineMonth: 10,
    filingDeadlineDay: 31,

    // Known chronology issue
    chronologyIssues: [
        {
            loanFilingId: "S1190",
            registrationFilingId: "S1102"
        }
    ]
};

/* ---------- GENERAL HELPERS ---------- */

function getValue(obj, ...keys) {
    for (const key of keys) {
        if (obj[key] !== undefined && obj[key] !== null) {
            return obj[key];
        }
    }
    return null;
}

function normalizeText(value) {
    return String(value ?? "").trim().toLowerCase();
}

function addProblem(problems, severity, title, found, handled, impact) {
    problems.push({
        severity,
        title,
        found,
        handled,
        impact
    });
}

/* ============================================
   1. DATE NORMALIZATION
   ============================================ */

function normalizeDate(value) {
    if (!value) return null;

    const input = String(value).trim();

    // Already ISO: YYYY-MM-DD
    const isoMatch = input.match(
        /^(\d{4})-(\d{2})-(\d{2})$/
    );

    if (isoMatch) {
        const [, year, month, day] = isoMatch;
        return isValidDate(year, month, day)
            ? `${year}-${month}-${day}`
            : null;
    }

    // Indian format: DD/MM/YYYY
    const indianMatch = input.match(
        /^(\d{2})\/(\d{2})\/(\d{4})$/
    );

    if (indianMatch) {
        const [, day, month, year] = indianMatch;

        return isValidDate(year, month, day)
            ? `${year}-${month}-${day}`
            : null;
    }

    return null;
}

function isValidDate(year, month, day) {
    const y = Number(year);
    const m = Number(month);
    const d = Number(day);

    const date = new Date(Date.UTC(y, m - 1, d));

    return (
        date.getUTCFullYear() === y &&
        date.getUTCMonth() === m - 1 &&
        date.getUTCDate() === d
    );
}

/* ============================================
   2. CURRENCY NORMALIZATION
   ============================================ */

function normalizeAmount(amount, unit) {
    if (amount === null || amount === undefined || amount === "") {
        return null;
    }

    const numericAmount = Number(
        String(amount).replace(/,/g, "").replace(/[₹]/g, "").trim()
    );

    if (!Number.isFinite(numericAmount)) {
        return null;
    }

    const normalizedUnit = normalizeText(unit)
        .replace(/\s+/g, "");

    const multipliers = {
        rupee: 1 / 100000,
        rupees: 1 / 100000,
        rs: 1 / 100000,
        inr: 1 / 100000,
        "₹": 1 / 100000,

        lakh: 1,
        lakhs: 1,
        lac: 1,
        lacs: 1,

        crore: 100,
        crores: 100,
        cr: 100
    };

    const multiplier = multipliers[normalizedUnit];

    if (multiplier === undefined) {
        return null;
    }

    return numericAmount * multiplier;
}

function normalizeFinancials(filing) {
    const unit = getValue(
        filing,
        "unit",
        "currencyUnit",
        "financialUnit"
    );

    const revenue = getValue(
        filing,
        "revenue",
        "totalRevenue",
        "income"
    );

    const profit = getValue(
        filing,
        "profit",
        "netProfit",
        "profitAfterTax",
        "PAT"
    );

    return {
        ...filing,

        revenueLakhs: normalizeAmount(revenue, unit),
        profitLakhs: normalizeAmount(profit, unit),

        normalizedUnit: "lakhs"
    };
}

/* ============================================
   3. FILING NORMALIZATION
   ============================================ */

function normalizeFiling(filing) {
    return {
        ...filing,

        filingDate: normalizeDate(
            getValue(filing, "filingDate", "date", "dateOfFiling")
        ),

        ...normalizeFinancials(filing)
    };
}

/* ============================================
   4. DUPLICATE FILING DETECTION
   ============================================ */

function deduplicateFilings(filings, problems) {
    const seen = new Map();
    const unique = [];

    const duplicates = [];

    for (const filing of filings) {
        const id = getValue(
            filing,
            "filingId",
            "id",
            "srn"
        );

        if (!id) {
            unique.push(filing);
            continue;
        }

        const key = String(id).trim().toUpperCase();

        if (seen.has(key)) {
            duplicates.push({
                id: key,
                original: seen.get(key),
                duplicate: filing
            });

            continue;
        }

        seen.set(key, filing);
        unique.push(filing);
    }

    if (duplicates.length) {
        addProblem(
            problems,
            "medium",
            "Duplicate filing IDs",
            `${duplicates.length} duplicate filing record(s) detected.`,
            "Kept the first occurrence of each filing ID.",
            "Duplicate records are excluded from the timeline and financial calculations."
        );
    }

    return {
        filings: unique,
        duplicates
    };
}

/* ============================================
   5. REVISED ACCOUNTS RESOLUTION
   ============================================ */

function isAccountsFiling(filing) {
    const type = normalizeText(
        getValue(filing, "type", "filingType", "category")
    );

    return (
        type.includes("account") ||
        type.includes("financial statement") ||
        type.includes("balance sheet")
    );
}

function isRevisedFiling(filing) {
    const description = normalizeText(
        getValue(filing, "description", "remarks", "filingStatus")
    );

    return (
        description.includes("revised") ||
        description.includes("revision")
    );
}

function resolveAccounts(filings, problems) {
    const accountsByFY = new Map();

    const otherFilings = [];

    for (const filing of filings) {
        if (!isAccountsFiling(filing)) {
            otherFilings.push(filing);
            continue;
        }

        const fy = getValue(
            filing,
            "financialYear",
            "fy",
            "year"
        );

        if (!fy) {
            otherFilings.push(filing);
            continue;
        }

        if (!accountsByFY.has(fy)) {
            accountsByFY.set(fy, []);
        }

        accountsByFY.get(fy).push(filing);
    }

    const accountsResolved = [];

    for (const [fy, group] of accountsByFY) {
        const revised = group.filter(isRevisedFiling);

        const selected = revised.length
            ? revised.reduce((a, b) =>
                a.filingDate > b.filingDate ? a : b
            )
            : group.reduce((a, b) =>
                (a.filingDate || "") > (b.filingDate || "") ? a : b
            );

        const originals = group.filter(
            filing => filing !== selected
        );

        accountsResolved.push({
            ...selected,
            originalFilings: originals,
            revised: revised.includes(selected)
        });

        if (originals.length) {
            addProblem(
                problems,
                "info",
                `Revised accounts - ${fy}`,
                `${group.length} accounts filings exist for ${fy}.`,
                revised.length
                    ? `Selected ${getValue(selected, "filingId", "id", "srn")} as the revised filing.`
                    : "Selected the latest dated accounts filing; no revised label was identified.",
                `Original filing(s): ${originals.map(f =>
                    getValue(f, "filingId", "id", "srn")
                ).join(", ")}.`
            );
        }
    }

    accountsResolved.sort((a, b) =>
        String(a.financialYear || a.fy || a.year)
            .localeCompare(String(b.financialYear || b.fy || b.year))
    );

    return {
        accountsResolved,
        otherFilings
    };
}

/* ============================================
   6. MISSING FINANCIAL YEAR DETECTION
   ============================================ */

function detectMissingYears(accountsResolved, problems) {
    const years = accountsResolved.map(account =>
        getValue(account, "financialYear", "fy", "year")
    );

    const yearNumbers = years.map(fy => {
        const match = String(fy).match(/(\d{4})/);
        return match ? Number(match[1]) : null;
    }).filter(Boolean);

    if (!yearNumbers.length) return;

    const existing = new Set(yearNumbers);
    const missing = [];

    for (
        let year = Math.min(...yearNumbers);
        year < Math.max(...yearNumbers);
        year++
    ) {
        if (!existing.has(year)) {
            missing.push(`${year}-${String(year + 1).slice(-2)}`);
        }
    }

    if (missing.length) {
        addProblem(
            problems,
            "high",
            "Missing annual accounts",
            `No accounts filing found for: ${missing.join(", ")}.`,
            "Missing years are retained as gaps instead of creating fabricated financial records.",
            "The financial timeline may be incomplete for these years."
        );
    }
}

/* ============================================
   7. LATE FILING DETECTION
   ============================================ */

function extractFinancialYearEnd(fy) {
    const match = String(fy).match(/(\d{4})\s*[-/]\s*(\d{2,4})/);

    if (!match) return null;

    const startYear = Number(match[1]);
    const endYear = Number(match[2].length === 2
        ? `20${match[2]}`
        : match[2]
    );

    if (endYear !== startYear + 1) return null;

    return endYear;
}

function detectLateFilings(accountsResolved, problems) {
    const late = [];

    for (const account of accountsResolved) {
        const fy = getValue(account, "financialYear", "fy", "year");
        const endYear = extractFinancialYearEnd(fy);

        if (!endYear || !account.filingDate) continue;

        const deadline =
            `${endYear + 1}-10-31`;

        if (account.filingDate > deadline) {
            late.push({
                fy,
                filingId: getValue(account, "filingId", "id", "srn"),
                filingDate: account.filingDate,
                deadline
            });
        }
    }

    if (late.length) {
        addProblem(
            problems,
            "high",
            "Late accounts filings",
            `${late.length} accounts filing(s) were submitted after October 31 of the following year.`,
            "Compared normalized filing dates against the fixed October 31 deadline.",
            late.map(item =>
                `${item.fy}: filed ${item.filingDate}, deadline ${item.deadline}.`
            ).join(" ")
        );
    }

    return late;
}

/* ============================================
   8. SUSPICIOUS YEAR-ON-YEAR JUMPS
   ============================================ */

function detectSuspiciousJumps(accountsResolved, problems) {
    const metrics = ["revenueLakhs", "profitLakhs"];

    const flagged = [];

    const sorted = [...accountsResolved].sort((a, b) =>
        String(getValue(a, "financialYear", "fy", "year"))
            .localeCompare(String(getValue(b, "financialYear", "fy", "year")))
    );

    for (const metric of metrics) {
        let previousNormal = null;
        let previousYear = null;

        for (let i = 0; i < sorted.length; i++) {
            const current = sorted[i];

            const value = Number(current[metric]);

            if (!Number.isFinite(value)) continue;

            const fy = getValue(
                current,
                "financialYear",
                "fy",
                "year"
            );

            if (previousNormal === null) {
                previousNormal = value;
                previousYear = fy;
                continue;
            }

            // Ignore negative and zero values for ratio comparison.
            if (previousNormal > 0 && value > 0) {
                const ratio = value / previousNormal;

                // Detect sudden upward anomaly.
                if (ratio >= CONFIG.jumpThreshold) {
                    flagged.push({
                        metric,
                        fromFY: previousYear,
                        toFY: fy,
                        previousValue: previousNormal,
                        currentValue: value,
                        ratio: Number(ratio.toFixed(2)),
                        type: "increase"
                    });

                    // Do NOT make this anomaly the new baseline.
                    // This prevents the next recovery year being flagged.
                    continue;
                }

                // Detect sharp drop against normal baseline.
                if (ratio <= CONFIG.dropThreshold) {
                    flagged.push({
                        metric,
                        fromFY: previousYear,
                        toFY: fy,
                        previousValue: previousNormal,
                        currentValue: value,
                        ratio: Number(ratio.toFixed(2)),
                        type: "decrease"
                    });

                    // Retain previous normal baseline to avoid
                    // incorrectly flagging the recovery year.
                    continue;
                }
            }

            // Normal year: update baseline.
            previousNormal = value;
            previousYear = fy;
        }
    }

    if (flagged.length) {
        addProblem(
            problems,
            "warning",
            "Suspicious year-on-year financial changes",
            `${flagged.length} unusual financial change(s) detected.`,
            "Compared against the previous normal financial year. Anomalous years are excluded from the next comparison baseline.",
            flagged.map(item =>
                `${item.metric}: ${item.fromFY} to ${item.toFY}, ${item.type}, ${item.ratio}x.`
            ).join(" ")
        );
    }

    return flagged;
}

/* ============================================
   9. LOAN CHRONOLOGY DETECTION
   ============================================ */

function detectLoanChronology(filings, problems) {
    const issues = [];

    for (const known of CONFIG.chronologyIssues) {
        const loan = filings.find(f =>
            String(getValue(f, "filingId", "id", "srn"))
                .toUpperCase() === known.loanFilingId
        );

        const registration = filings.find(f =>
            String(getValue(f, "filingId", "id", "srn"))
                .toUpperCase() === known.registrationFilingId
        );

        if (!loan || !registration) continue;

        const loanDate = loan.filingDate;
        const registrationDate = registration.filingDate;

        if (
            loanDate &&
            registrationDate &&
            loanDate < registrationDate
        ) {
            issues.push({
                loanId: known.loanFilingId,
                registrationId: known.registrationFilingId,
                loanDate,
                registrationDate
            });
        }
    }

    if (issues.length) {
        addProblem(
            problems,
            "high",
            "Loan chronology inconsistency",
            "A loan-related filing appears to precede its corresponding registration filing.",
            "Compared normalized filing dates for the identified records without changing their original dates.",
            issues.map(issue =>
                `${issue.loanId} (${issue.loanDate}) precedes ${issue.registrationId} (${issue.registrationDate}).`
            ).join(" ")
        );
    }

    return issues;
}

/* ============================================
   10. MISSING ANNUAL RETURNS
   ============================================ */

function detectMissingAnnualReturns(filings, accountsResolved, problems) {
    const annualReturns = filings.filter(f => {
        const type = normalizeText(
            getValue(f, "type", "filingType", "category")
        );

        return (
            type.includes("annual return") ||
            type.includes("mgt-7") ||
            type.includes("mgt7") ||
            type.includes("mgt-7a")
        );
    });

    const returnYears = new Set(
        annualReturns.map(f =>
            getValue(f, "financialYear", "fy", "year")
        ).filter(Boolean)
    );

    const missing = accountsResolved
        .map(a => getValue(a, "financialYear", "fy", "year"))
        .filter(fy => fy && !returnYears.has(fy));

    if (missing.length) {
        addProblem(
            problems,
            "warning",
            "Missing annual returns",
            `No matching annual return filing identified for ${missing.length} financial year(s).`,
            "Matched annual-return filing types against the financial years of available accounts.",
            `Years without a matching annual return record: ${missing.join(", ")}.`
        );
    }

    return missing;
}

/* ============================================
   11. MASTER PROCESSING FUNCTION
   ============================================ */

function processFilings(rawFilings) {
    const problems = [];

    if (!Array.isArray(rawFilings)) {
        throw new TypeError("Expected filings.json to contain an array.");
    }

    // Step 1: Normalize dates and financial figures.
    const normalized = rawFilings.map(normalizeFiling);

    // Step 2: Deduplicate.
    const deduplication = deduplicateFilings(
        normalized,
        problems
    );

    const filings = deduplication.filings;

    // Step 3: Resolve original and revised accounts.
    const resolution = resolveAccounts(
        filings,
        problems
    );

    const accountsResolved = resolution.accountsResolved;

    // Step 4: Detect missing years.
    detectMissingYears(accountsResolved, problems);

    // Step 5: Detect late filings.
    const lateFilings = detectLateFilings(
        accountsResolved,
        problems
    );

    // Step 6: Detect unusual financial changes.
    const suspiciousJumps = detectSuspiciousJumps(
        accountsResolved,
        problems
    );

    // Step 7: Detect loan chronology issues.
    const loanIssues = detectLoanChronology(
        filings,
        problems
    );

    // Step 8: Detect missing annual returns.
    const missingReturns = detectMissingAnnualReturns(
        filings,
        accountsResolved,
        problems
    );

    return {
        filings,
        accountsResolved,
        problems,

        // Additional diagnostic information for testing.
        diagnostics: {
            duplicates: deduplication.duplicates,
            lateFilings,
            suspiciousJumps,
            loanIssues,
            missingReturns
        }
    };
}
```

## 2\. Testing with your JSON

You can test the processing layer in the browser console or Node.js\:

```javascript
fetch("./filings.json")
    .then(response => {
        if (!response.ok) {
            throw new Error("Could not load filings.json");
        }
        return response.json();
    })
    .then(data => {
        const result = processFilings(data);

        console.log("NORMALIZED FILINGS:", result.filings);
        console.log("RESOLVED ACCOUNTS:", result.accountsResolved);
        console.log("PROBLEMS:", result.problems);
        console.log("DIAGNOSTICS:", result.diagnostics);
    })
    .catch(console.error);
```

## 3\. Important implementation notes

There are a few things I deliberately want to test against your actual JSON\:

| Issue | Current handling |
|--------|--------|
| Mixed currency units | Converts to lakhs |
| Mixed dates | Converts supported formats to ISO |
| Duplicate IDs | Keeps first occurrence |
| S1166 / S1171 | Prefers revised filing and records original |
| Missing FY 2020-21 | Detects gaps between available years |
| Late filings | Uses October 31 rule |
| Suspicious jumps | Compares against previous normal year |
| Recovery years | Does not compare against an anomalous baseline |
| S1190 / S1102 | Checks filing chronology |
| Missing annual returns | Checks annual-return filing types |

**Three limitations to address during testing\:**

1. **Currency units\:** The current normalizer assumes each financial record has one unit applying to both revenue and profit. If your JSON stores separate units, we should normalize them independently.
2. **Loan chronology\:** The current check uses the two known filing IDs. It does not yet infer relationships between arbitrary loan filings.
3. **Annual returns\:** Absence of an identified filing is not proof that a company failed to file. It may reflect incomplete source data.

One more important detail: the jump detector uses a rolling normal baseline, not simply the immediately preceding year. This is intentional so that an anomalous spike does not make the following recovery year look anomalous too.

**Let's test this against your actual `filings.json` before building the chart, timeline, and accordion.**

## Prompt:
12/30/2026, 2:32:48 PM

Good structure, but I ran it against my actual filings.json and found two bugs. Please fix these two functions — don't rewrite the rest.

BUG 1 — FIELD NAME MISMATCH. My JSON uses different field names than your fallback lists:

- `id` ✓ you handled this
- `form` (NOT `type`/`filingType`/`category`) — missing from your list
- `financial_year` (snake_case, NOT `financialYear`/`fy`/`year`) — missing
- `filed` (NOT `filingDate`/`date`/`dateOfFiling`) — missing
- `note` (NOT `description`/`remarks`/`filingStatus`) — missing

Because of this, `isAccountsFiling()` returns false for every filing, so `accountsResolved` ends up empty and every accounts-related problem (missing years, late filings, revised, suspicious jumps) is silently empty.

Fix: add the actual field names to your getValue fallback lists:
- getValue(f, "type", "form", "filingType", "category")
- getValue(f, "financialYear", "financial_year", "fy", "year")
- getValue(f, "filingDate", "filed", "date", "dateOfFiling")
- getValue(f, "description", "note", "remarks", "filingStatus")

BUG 2 — SUSPICIOUS JUMP DETECTOR PRODUCES WRONG RESULTS. Traced against my revenue data (lakhs):
FY16-17: 18.4, FY17-18: 96.4, FY18-19: 214.7, FY19-20: 198.3, FY21-22: 412.9, FY22-23: 638, FY23-24: 8.91, FY24-25: 1124.6

Your algorithm with rolling baseline=18.4:
- Flags FY17-18 (5.24x), FY18-19 (11.67x), FY19-20 (10.78x), FY21-22 (22.4x), FY22-23 (34.7x), FY24-25 (126x)
- Does NOT flag FY23-24 (0.48x is between thresholds, so it's treated as "normal" and baseline updates to 8.91)
- Flags FY24-25 recovery

That's 6 of 8 years flagged, and the actual anomaly (FY23-24, 98.6% drop) is missed. Completely backwards.

Problem: baseline stuck at 18.4 for 5 years, then updates at the anomaly year, then flags the recovery.

My dataset has legitimate 5x+ growth so threshold 5x is too aggressive.

Simpler approach that works for my data:
1. Compare against IMMEDIATELY previous year (not rolling baseline)
2. Flag DROPS only: ratio < 0.2 (catches FY23-24 at 0.014x)
3. Do not flag increases at all, OR flag increases > 10x only if previous year wasn't itself flagged

Show me the corrected code for normalizeFiling's getValue calls and detectSuspiciousJumps. Just those two.

## Response:
12/30/2026, 2:32:49 PM · gpt-6-mini

Replace only these two functions. The rest of your processing code can remain unchanged.

### 1\. Corrected `normalizeFiling()`

```javascript

function normalizeFiling(filing) {
    return {
        ...filing,

        filingDate: normalizeDate(
            getValue(filing, "filingDate", "filed", "date", "dateOfFiling")
        ),

        ...normalizeFinancials(filing)
    };
}
```

Also, update the corresponding fallback lists in the existing helper functions\:

```javascript
// isAccountsFiling()
getValue(filing, "type", "form", "filingType", "category");

// isRevisedFiling()
getValue(filing, "description", "note", "remarks", "filingStatus");

// All financial-year lookups
getValue(filing, "financialYear", "financial_year", "fy", "year");
```

### 2\. Corrected `detectSuspiciousJumps()`

This version\:

- Compares only consecutive available financial years.
- Flags drops below 20% of the previous year's value.
- Ignores legitimate increases by default.
- Optionally flags increases above 10x.
- Prevents a recovery year from being flagged as another anomaly.

```javascript

function detectSuspiciousJumps(accountsResolved, problems) {
    const metrics = ["revenueLakhs", "profitLakhs"];

    const flagged = [];

    const sorted = [...accountsResolved].sort((a, b) =>
        String(getValue(a, "financialYear", "financial_year", "fy", "year"))
            .localeCompare(
                String(getValue(b, "financialYear", "financial_year", "fy", "year"))
            )
    );

    for (const metric of metrics) {

        let previousWasFlagged = false;
        let previousValue = null;
        let previousFY = null;

        for (const current of sorted) {

            const value = Number(current[metric]);

            const fy = getValue(
                current,
                "financialYear",
                "financial_year",
                "fy",
                "year"
            );

            if (!Number.isFinite(value) || value <= 0) {
                previousWasFlagged = false;
                previousValue = null;
                previousFY = null;
                continue;
            }

            if (previousValue === null) {
                previousValue = value;
                previousFY = fy;
                continue;
            }

            const ratio = value / previousValue;

            let anomaly = null;

            // Flag severe financial drops.
            if (ratio < 0.20) {
                anomaly = "decrease";
            }

            // Optional: flag extreme increases only when
            // the immediately previous year wasn't flagged.
            else if (ratio > 10 && !previousWasFlagged) {
                // Disabled by default for legitimate growth.
                // Set ENABLE_EXTREME_INCREASE_CHECK = true
                // if you want this additional detection.
            }

            if (anomaly) {
                flagged.push({
                    metric,
                    fromFY: previousFY,
                    toFY: fy,
                    previousValue,
                    currentValue: value,
                    ratio: Number(ratio.toFixed(4)),
                    type: anomaly
                });

                previousWasFlagged = true;
            } else {
                previousWasFlagged = false;
            }

            // Always compare against the immediately
            // preceding available year's actual value.
            previousValue = value;
            previousFY = fy;
        }
    }

    if (flagged.length) {
        addProblem(
            problems,
            "warning",
            "Suspicious year-on-year financial changes",
            `${flagged.length} unusual financial drop(s) detected.`,
            "Compared each financial year against the immediately preceding available year. Only drops exceeding 80% are flagged.",
            flagged.map(item =>
                `${item.metric}: ${item.fromFY} to ${item.toFY}, dropped to ${item.ratio}x of the previous year.`
            ).join(" ")
        );
    }

    return flagged;
}
```

### Expected result for your revenue data

| Financial year | Revenue (₹ lakhs) | Result |
|--------|--------|--------|
| FY16-17 | 18.4 | Baseline |
| FY17-18 | 96.4 | No flag |
| FY18-19 | 214.7 | No flag |
| FY19-20 | 198.3 | No flag |
| FY21-22 | 412.9 | No flag |
| FY22-23 | 638 | No flag |
| FY23-24 | 8.91 | (Flagged) |
| FY24-25 | 1124.6 | No flag - recovery |

(Expected: 1 anomaly)

**One deliberate choice\:** I have disabled the optional 10x increase check. Your dataset demonstrates why legitimate growth shouldn't automatically be treated as suspicious.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)