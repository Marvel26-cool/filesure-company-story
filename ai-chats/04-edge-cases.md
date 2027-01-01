# Vanilla JS Error Handling CHAT4

**User:** Anonymous  
**Created:** 12/30/2026 14:33:44  
**Updated:** 1/1/2027 14:34:06  
**Exported:** 1/1/2027 14:52:51  
**Link:** [https://chatgpt.com/c/6b34c8ef-a5cc-83ee-beed-692291d3e037](https://chatgpt.com/c/6b34c8ef-a5cc-83ee-beed-692291d3e037)  

## Prompt:
12/30/2026, 2:33:46 PM

My page loads filings.json, normalizes currency to lakhs, detects problems (duplicates, missing years, late filings, suspicious drops, loan-order issues), and renders a chart + timeline + problems accordion.

The brief explicitly requires: "what it shows when the input is empty, wrong, or very long."

Show me vanilla JS to handle each case:

1. EMPTY — filings.json missing, server returns 404, JSON is malformed, or the filings array is empty → show a friendly empty-state panel and hide all data sections. No console errors.

2. WRONG — revenue is a string like "₹2.4 Cr" instead of a number, or a unit is "thousands" (not in my multiplier table), or a date is "2019-13-45" (invalid month/day), or a director field is null → page must not crash. Bad values become null (excluded from chart, shown as "—" in timeline). The rest of the page still renders.

3. VERY LONG — 50 years of filings, 200+ events. Timeline should scroll without lag. Chart shows all years but labels don't overlap. No memory issues.

No libraries. Show the actual code. I'll test each case with modified data.

## Response:
12/30/2026, 2:33:47 PM · gpt-6-mini

You can handle all three cases with vanilla JavaScript without adding any libraries. The key is to **validate and normalize each filing independently**, so one bad record never prevents the remaining records from rendering.

Below is a self-contained implementation you can adapt to your existing page. It covers loading, validation, empty states, timeline rendering, and performance for large datasets.

## 1\. HTML structure

Keep your existing chart and timeline elements, but make sure the data sections have identifiable containers.

```html
<div id="emptyState" hidden>
    <h2>No filing data available</h2>
    <p>
        We couldn't find usable filing records.
        Please check the data source and try again.
    </p>
    <button onclick="loadFilings()">Retry</button>
</div>

<div id="dataSections" hidden>
    <section id="chartSection">
        <canvas id="revenueChart"></canvas>
    </section>

    <section id="timelineSection">
        <h2>Filing Timeline</h2>
        <div id="timeline"></div>
    </section>

    <section id="problemsSection">
        <h2>Detected Problems</h2>
        <div id="problems"></div>
    </section>
</div>
```

## 2\. EMPTY - Handle missing, malformed or empty JSON

This handles\:

- Missing `filings.json`\.
- HTTP 404 and other unsuccessful responses.
- Invalid JSON syntax.
- Missing `filings` property.
- Empty filings array.

```javascript
async function loadFilings() {
    const emptyState = document.getElementById("emptyState");
    const dataSections = document.getElementById("dataSections");

    emptyState.hidden = true;
    dataSections.hidden = true;

    try {
        const response = await fetch("./filings.json");

        if (!response.ok) {
            throw new Error("Filing data unavailable");
        }

        const data = await response.json();

        if (!data || !Array.isArray(data.filings) ||
            data.filings.length === 0) {
            throw new Error("No filing records found");
        }

        const filings = normalizeFilings(data.filings);

        if (filings.length === 0) {
            throw new Error("No usable filing records found");
        }

        dataSections.hidden = false;

        renderPage(filings);

    } catch (error) {
        // Expected loading and parsing failures are handled silently.
        emptyState.hidden = false;
        dataSections.hidden = true;
    }
}
```

Call it when the page loads\:

```javascript
document.addEventListener("DOMContentLoaded", loadFilings);
```

Notice that the error is caught rather than allowed to become an unhandled promise rejection.

## 3\. WRONG - Validate and normalize bad values

This is the most important part.

Instead of trusting the JSON, create a normalized object with safe values.

### A. Currency normalization

Supports numeric values and known units. Invalid strings and unknown units become `null`\.

```javascript
const UNIT_MULTIPLIERS = {
    rupees: 1 / 100000,
    lakhs: 1,
    crores: 100,
    thousands: 1 / 1000
};

function normalizeRevenue(value, unit) {
    if (typeof value !== "number" || !Number.isFinite(value)) {
        return null;
    }

    if (typeof unit !== "string") {
        return null;
    }

    const multiplier = UNIT_MULTIPLIERS[unit.toLowerCase()];

    if (multiplier === undefined) {
        return null;
    }

    const result = value * multiplier;

    return Number.isFinite(result) ? result : null;
}
```

For example\:

| Input | Output (lakhs) |
|--------|--------|
| 2.4, crores | 240 |
| 500, thousands | 0.5 |
| 250000, rupees | 2.5 |
| "₹2.4 Cr", crores | null |
| 2.4, millions | null |
| null, lakhs | null |

**Important\:** `"thousands"` is included here as a known unit. If you want it treated as unsupported, remove that entry from the multiplier table.

### B. Date validation

JavaScript's `Date` constructor can normalize some invalid dates, so validate the components explicitly.

```javascript
function normalizeDate(value) {
    if (typeof value !== "string") {
        return null;
    }

    const match = value.match(
        /^(\d{4})-(\d{2})-(\d{2})$/
    );

    if (!match) return null;

    const year = Number(match[1]);
    const month = Number(match[2]);
    const day = Number(match[3]);

    const date = new Date(0);
    date.setUTCHours(0, 0, 0, 0);
    date.setUTCFullYear(year, month - 1, day);

    if (
        date.getUTCFullYear() !== year ||
        date.getUTCMonth() !== month - 1 ||
        date.getUTCDate() !== day
    ) {
        return null;
    }

    return value;
}
```

Examples\:

```javascript
normalizeDate("2019-12-31"); // Valid
normalizeDate("2019-13-45"); // null
normalizeDate("2019-02-29"); // null
normalizeDate("2020-02-29"); // Valid
```

### C. Safe director field

```javascript
function normalizeDirector(value) {
    if (typeof value !== "string" || !value.trim()) {
        return null;
    }

    return value.trim();
}
```

### D. Normalize each filing independently

This function assumes your JSON uses `form`, `financial_year`, `revenue`, `unit`, `date`, and `director`\.

Adjust only the source field names if your existing JSON differs.

```javascript
function normalizeFilings(filings) {
    return filings
        .filter(item =>
            item !== null &&
            typeof item === "object" &&
            !Array.isArray(item)
        )
        .map(item => ({
            id: item.id ?? null,

            form: typeof item.form === "string"
                ? item.form
                : null,

            financial_year:
                typeof item.financial_year === "string"
                    ? item.financial_year
                    : null,

            revenue: normalizeRevenue(
                item.revenue,
                item.unit
            ),

            date: normalizeDate(item.date),

            director: normalizeDirector(item.director),

            unit: typeof item.unit === "string"
                ? item.unit
                : null
        }));
}
```

The important principle: one malformed field does not invalidate the entire filing.

## 4\. VERY LONG - Optimize timeline rendering

For 50 years and 200+ events, avoid repeatedly rebuilding the entire DOM.

Use a document fragment and append the records in one operation.

```javascript
function renderTimeline(filings) {
    const timeline = document.getElementById("timeline");

    const fragment = document.createDocumentFragment();

    const sorted = [...filings].sort((a, b) => {
        return (a.date || "").localeCompare(b.date || "");
    });

    for (const filing of sorted) {
        const event = document.createElement("div");

        event.className = "timeline-event";

        const date = document.createElement("span");
        date.textContent = filing.date || "-";

        const form = document.createElement("span");
        form.textContent = filing.form || "-";

        const director = document.createElement("span");
        director.textContent = filing.director || "-";

        event.append(date, form, director);

        fragment.appendChild(event);
    }

    timeline.replaceChildren(fragment);
}
```

### CSS for scrolling

```css
#timeline {
    max-height: 600px;
    overflow-y: auto;
    overflow-x: hidden;
    contain: content;
}

.timeline-event {
    display: grid;
    grid-template-columns: 130px 150px 1fr;
    gap: 16px;
    padding: 12px;
    border-bottom: 1px solid #ddd;
    content-visibility: auto;
    contain-intrinsic-size: auto 48px;
}
```

This gives you\:

- A fixed-height scrolling timeline.
- Fewer DOM operations.
- Deferred rendering of off-screen event content in supporting browsers.
- No need to create hundreds of separate rendering operations.

## 5\. Chart - Show all years without overlapping labels

Since you aren't using libraries, use the Canvas API.

The chart should retain all data points while displaying fewer year labels when space is limited.

```javascript
function renderChart(filings) {
    const canvas = document.getElementById("revenueChart");
    const ctx = canvas.getContext("2d");

    const data = filings
        .filter(f => f.revenue !== null && f.financial_year)
        .sort((a, b) =>
            a.financial_year.localeCompare(b.financial_year)
        );

    const width = canvas.clientWidth;
    const height = 320;
    const dpr = window.devicePixelRatio || 1;

    canvas.width = width * dpr;
    canvas.height = height * dpr;

    canvas.style.height = height + "px";

    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

    ctx.clearRect(0, 0, width, height);

    if (data.length === 0) {
        ctx.fillText("No valid revenue data available", 20, 40);
        return;
    }

    const padding = {
        top: 20,
        right: 20,
        bottom: 45,
        left: 55
    };

    const chartWidth = width - padding.left - padding.right;
    const chartHeight = height - padding.top - padding.bottom;

    const maxValue = Math.max(
        ...data.map(f => f.revenue),
        1
    );

    const minValue = Math.min(
        ...data.map(f => f.revenue),
        0
    );

    const range = maxValue - minValue || 1;

    const x = index =>
        padding.left +
        (index / Math.max(data.length - 1, 1)) * chartWidth;

    const y = value =>
        padding.top +
        chartHeight -
        ((value - minValue) / range) * chartHeight;

    // Draw revenue line.
    ctx.beginPath();

    data.forEach((filing, index) => {
        if (index === 0) {
            ctx.moveTo(x(index), y(filing.revenue));
        } else {
            ctx.lineTo(x(index), y(filing.revenue));
        }
    });

    ctx.strokeStyle = "#8b7bd8";
    ctx.lineWidth = 2;
    ctx.stroke();

    // Draw all data points.
    data.forEach((filing, index) => {
        ctx.beginPath();
        ctx.arc(x(index), y(filing.revenue), 3, 0, Math.PI * 2);
        ctx.fillStyle = "#8b7bd8";
        ctx.fill();
    });

    // Draw only labels that fit.
    const labelInterval = Math.max(
        1,
        Math.ceil(data.length / Math.floor(chartWidth / 65))
    );

    ctx.fillStyle = "#888";
    ctx.font = "11px Arial";
    ctx.textAlign = "center";

    data.forEach((filing, index) => {
        if (
            index % labelInterval === 0 ||
            index === data.length - 1
        ) {
            ctx.fillText(
                filing.financial_year,
                x(index),
                height - 15
            );
        }
    });
}
```

**Important distinction\:** All revenue points are plotted. Only the text labels are reduced.

For very large datasets, also avoid using `Math.max(...largeArray)` because spreading extremely large arrays can exceed argument limits. For your current 50-year requirement, it is unlikely to be a problem, but a loop is safer.

## 6\. Connect everything

```javascript
function renderPage(filings) {
    renderChart(filings);
    renderTimeline(filings);

    // Keep your existing problem detection functions.
    const problems = detectProblems(filings);

    renderProblems(problems);
}
```

Here, `detectProblems()` and `renderProblems()` represent your existing functions. Keep your existing duplicate, missing-year, late-filing, suspicious-drop and loan-order logic.

---

## 7\. Test checklist

Use these test cases against your modified `filings.json`\.

| Test | Modified input | Expected result |
|--------|--------|--------|
| Missing file | Rename filings.json | Empty state |
| HTTP 404 | Request nonexistent JSON | Empty state |
| Malformed JSON | `{ "filings": ` | Empty state |
| Empty array | `"filings": []` | Empty state |
| Invalid revenue | `"revenue": "₹2.4 Cr"` | Revenue null |
| Unknown unit | `"unit": "millions"` | Revenue null |
| Invalid date | `"date": "2019-13-45"` | Date null |
| Null director | `"director": null` | Director displays - |
| Long timeline | 200+ events | Scrollable timeline |
| Long history | 50 years | All chart points visible |

## 8\. One additional recommendation

For the long-data requirement, don't introduce pagination that hides older years from the chart. Your brief explicitly says the chart must show all years.

Use these three principles\:

1. **Data integrity\:** Invalid fields become `null`, not fabricated values.
2. **Fault isolation\:** One bad filing never stops the remaining filings from rendering.
3. **Rendering efficiency\:** Batch DOM updates, use a scroll container, and selectively draw axis labels.

One detail to watch: the sample code assumes each filing has one revenue value. If multiple filings exist for the same financial year, decide whether your existing chart logic plots each filing or aggregates by year; don't silently discard duplicates because your problem detector needs to identify them.

## Prompt:
12/30/2026, 2:35:46 PM

Three fixes before we move on.

1. FIELD NAMES IN normalizeFilings — same class of bug as before, my actual JSON fields:

- `form` ✓ you got this
- `financial_year` ✓
- `revenue`, `unit` ✓
- `filed` (NOT "date") — you wrote `date: normalizeDate(item.date)` but my field is `filed`. Every date becomes null.
- `directors` (ARRAY, not "director") — for incorporation: `directors: ["Meera Joshi", "Arvind Rao"]`. Director change filings use `name: "Arvind Rao"`. Your `item.director` field doesn't exist anywhere in my data.

Fix: `date: normalizeDate(item.filed)` and handle both `directors` (array) and `name` (string) for director info.

2. CHART SECTION — MY PROJECT ALREADY USES CHART.JS.

You said "since you aren't using libraries, use the Canvas API." But my live page loads Chart.js via CDN and uses a dual-axis line chart — revenue left axis, profit right axis. You plotted revenue only. No profit. No dual axes.

Rewrite the "very long" chart handling for Chart.js:
- 50+ years on x-axis
- Revenue AND profit as two datasets
- Dual y-axes (revenue left, profit right)
- X-axis labels don't overlap (use Chart.js autoSkip or tick callback)
- All data points visible, not hidden

3. "THOUSANDS" MULTIPLIER IS OFF BY 10x.

Your table says 500, thousands = 0.5. But 500 thousand rupees = 500,000 rupees = 5 lakhs. Off by 10x. Your constant `thousands: 1/1000` should be `thousands: 1000/100000` = 0.01, so 500 × 0.01 = 5.

Give me just: corrected normalizeFilings, Chart.js version of long-data handling, and the fixed thousands multiplier. Keep it short.

## Response:
12/30/2026, 2:35:47 PM · gpt-6-mini

### 1\. Corrected `normalizeFilings()`

Handles `filed`, `directors` \(array), and `name` \(string).

```javascript
function normalizeFilings(filings) {
    return filings
        .filter(item =>
            item !== null &&
            typeof item === "object" &&
            !Array.isArray(item)
        )
        .map(item => ({
            id: item.id ?? null,

            form: typeof item.form === "string"
                ? item.form
                : null,

            financial_year:
                typeof item.financial_year === "string"
                    ? item.financial_year
                    : null,

            revenue: normalizeRevenue(item.revenue, item.unit),

            date: normalizeDate(item.filed),

            directors: Array.isArray(item.directors)
                ? item.directors.filter(
                    name => typeof name === "string" && name.trim()
                ).map(name => name.trim())
                : typeof item.name === "string" && item.name.trim()
                    ? [item.name.trim()]
                    : null
        }));
}
```

### 2\. Fixed thousands multiplier

Replace your multiplier table entry\:

```javascript
const UNIT_MULTIPLIERS = {
    rupees: 1 / 100000,
    lakhs: 1,
    crores: 100,
    thousands: 1000 / 100000
};
```

(Corrected) `500 × 0.01 = 5 lakhs`

### 3\. Chart.js - 50+ years, dual-axis, all data points

This assumes your Chart.js instance uses revenue and profit values already normalized to lakhs.

```javascript
let filingChart = null;

function renderChart(filings) {
    const canvas = document.getElementById("revenueChart");

    const data = [...filings]
        .filter(f =>
            f.financial_year &&
            (f.revenue !== null || f.profit !== null)
        )
        .sort((a, b) =>
            a.financial_year.localeCompare(b.financial_year)
        );

    if (filingChart) {
        filingChart.destroy();
    }

    filingChart = new Chart(canvas, {
        type: "line",

        data: {
            labels: data.map(f => f.financial_year),

            datasets: [
                {
                    label: "Revenue (₹ Lakhs)",
                    data: data.map(f => f.revenue),
                    yAxisID: "yRevenue",
                    borderColor: "#8b7bd8",
                    tension: 0.2,
                    spanGaps: false,
                    pointRadius: 3,
                    pointHoverRadius: 5
                },
                {
                    label: "Profit (₹ Lakhs)",
                    data: data.map(f => f.profit),
                    yAxisID: "yProfit",
                    borderColor: "#36a2a0",
                    tension: 0.2,
                    spanGaps: false,
                    pointRadius: 3,
                    pointHoverRadius: 5
                }
            ]
        },

        options: {
            responsive: true,
            maintainAspectRatio: false,

            interaction: {
                mode: "index",
                intersect: false
            },

            plugins: {
                legend: {
                    display: true
                }
            },

            scales: {
                x: {
                    ticks: {
                        autoSkip: true,
                        maxTicksLimit: 12,
                        maxRotation: 45,
                        minRotation: 0
                    }
                },

                yRevenue: {
                    type: "linear",
                    position: "left",
                    title: {
                        display: true,
                        text: "Revenue (₹ Lakhs)"
                    }
                },

                yProfit: {
                    type: "linear",
                    position: "right",
                    title: {
                        display: true,
                        text: "Profit (₹ Lakhs)"
                    },
                    grid: {
                        drawOnChartArea: false
                    }
                }
            }
        }
    });
}
```

**Important\:** Add `profit` to your `normalizeFilings()` output if it isn't already there\:

```javascript
profit: normalizeRevenue(item.profit, item.unit),
```

This keeps all data points in both datasets. `autoSkip` skips crowded axis labels, not data points.

Also, `destroy()` prevents old Chart.js instances from accumulating when the chart is refreshed.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)