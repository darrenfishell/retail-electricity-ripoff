---
style: "./styles/style.css"
---

```js
const json_content = await FileAttachment(`data/cost_comparison.json`).json();
const cost_db = await DuckDBClient.of({cost_db: json_content});

const year_summary = Array.from(await cost_db.sql`
    SELECT
        year::INTEGER AS year,
        SUM(res_cost_variance) AS variance
    FROM cost_db
    GROUP BY year
    ORDER BY year
`).map((d) => ({year: Number(d.year), variance: Number(d.variance)}));

const totals = Array.from(await cost_db.sql`
    SELECT
        SUM(res_cost_variance) AS total_variance,
        SUM(revenue) AS billed,
        SUM(revenue - res_cost_variance) AS at_standard_offer,
        MIN(year) AS min_year,
        MAX(year) AS max_year
    FROM cost_db
`)[0];

const total_variance = Number(totals.total_variance);
const min_year = Number(totals.min_year);
const max_year = Number(totals.max_year);
const years = year_summary.map((d) => d.year);
const year_range = `${min_year}–${max_year}`;

const fmtUSD = new Intl.NumberFormat("en-US", {style: "currency", currency: "USD", maximumFractionDigits: 0});
const fmtM = (v, digits = 1) => `${v < 0 ? "−" : ""}$${(Math.abs(v) / 1e6).toFixed(digits)}M`;
const formatted_total = `$${Math.round(total_variance / 1e6)} million`;

// First year of the unbroken run of overcharges that continues to today
const lastSavingsYear = Math.max(min_year - 1, ...year_summary.filter((d) => d.variance < 0).map((d) => d.year));
const streak_start = lastSavingsYear + 1;

// Shared year focus: hover or keyboard focus previews, click pins
const pinnedYear = Mutable(null);
const hoverYear = Mutable(null);
const setHoverYear = (year) => {
  const next = year == null ? null : Number(year);
  if (hoverYear.value !== next) hoverYear.value = next;
};
const pinYear = (year) => {
  const next = year == null ? null : Number(year);
  pinnedYear.value = pinnedYear.value === next ? null : next;
};

// Year picker is built once so keyboard focus survives reactive updates
const yearButtons = [null, ...years].map((year) => {
  const button = document.createElement("button");
  button.type = "button";
  button.textContent = year == null ? "All years" : String(year);
  button.dataset.year = year ?? "";
  button.addEventListener("click", () => (year == null ? (pinnedYear.value = null) : pinYear(year)));
  button.addEventListener("pointerenter", () => setHoverYear(year));
  button.addEventListener("pointerleave", () => setHoverYear(null));
  button.addEventListener("focus", () => setHoverYear(year));
  button.addEventListener("blur", () => setHoverYear(null));
  return button;
});
const yearPicker = document.createElement("fieldset");
yearPicker.className = "year-picker";
const legend = document.createElement("legend");
legend.textContent = "Show a year";
yearPicker.append(legend, ...yearButtons);

// Stable mount so line-chart hover/click survive reactive redraws
const lineChartMount = document.createElement("div");
lineChartMount.className = "line-chart-mount";

function yearFromLinePointer(event) {
  const root = lineChartMount.firstElementChild;
  if (!root?.scale) return null;
  const xScale = root.scale("x");
  const svg = root.tagName === "FIGURE" ? root.querySelector("svg") : root;
  const ctm = svg?.getScreenCTM?.();
  if (!xScale?.invert || !ctm) return null;
  const point = svg.createSVGPoint();
  point.x = event.clientX;
  point.y = event.clientY;
  const raw = Number(xScale.invert(point.matrixTransform(ctm.inverse()).x));
  if (!Number.isFinite(raw)) return null;
  const nearest = Math.round(raw);
  return years.includes(nearest) && Math.abs(nearest - raw) <= 0.6 ? nearest : null;
}

lineChartMount.addEventListener("pointermove", (event) => setHoverYear(yearFromLinePointer(event)));
lineChartMount.addEventListener("pointerleave", () => setHoverYear(null));
lineChartMount.addEventListener("click", (event) => {
  const year = yearFromLinePointer(event);
  if (year != null) pinYear(year);
});

// Shared palette
const C = {
  ink: "#1b2430",
  muted: "#5f6b78",
  rule: "#e3e8ec",
  standard: "#5b7083",
  overcharge: "#d7261e",
  faded: "#e6d3d2",
  fadedStandard: "#d3dae0"
};
```

```js
// The ledger's total counts up once on load: the page's single motion moment
const ledgerAmount = document.createElement("span");
ledgerAmount.className = "ledger-amount";
ledgerAmount.textContent = fmtUSD.format(total_variance);
{
  const reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  if (!reduce) {
    const duration = 1400;
    let frame;
    let start;
    const tick = (now) => {
      start ??= now;
      const t = Math.min(1, (now - start) / duration);
      const eased = 1 - Math.pow(1 - t, 3);
      ledgerAmount.textContent = fmtUSD.format(total_variance * eased);
      if (t < 1) frame = requestAnimationFrame(tick);
    };
    frame = requestAnimationFrame(tick);
    invalidation.then(() => cancelAnimationFrame(frame));
  }
}
```

<div class="hero">

# Maine’s retail electricity ripoff

Every year since ${streak_start}, Mainers who bought electricity from retail suppliers, some of whom sell door to door, paid more than they would have on the state’s standard offer. From ${min_year} to ${max_year}, the extra came to ${formatted_total}.

</div>

<div class="ledger-wrap">
  <table class="ledger">
    <caption>Residential electricity supply from retail suppliers, ${year_range}</caption>
    <tbody>
      <tr><th scope="row">Billed by retail suppliers</th><td>${fmtUSD.format(totals.billed)}</td></tr>
      <tr><th scope="row">Same power at the standard offer</th><td>${fmtUSD.format(totals.at_standard_offer)}</td></tr>
    </tbody>
    <tfoot>
      <tr><th scope="row">Paid above the standard offer</th><td>${ledgerAmount}</td></tr>
    </tfoot>
  </table>
  <p class="ledger-note">The standard offer is the default supply price that state regulators set each year. Customers get it unless they sign up with a retail supplier.</p>
</div>

```js
const focusYear = hoverYear ?? pinnedYear;
const yearScopeLabel = focusYear == null ? year_range : String(focusYear);
```

```js
// Keep the picker's pressed state in step with the pinned year
for (const button of yearButtons) {
  const year = button.dataset.year === "" ? null : Number(button.dataset.year);
  button.setAttribute("aria-pressed", String(year === pinnedYear));
}
```

```js
// Annual chart depends on pinnedYear only (not hover) so pointer handlers stay alive
const narrow = width < 640;
const barMargins = {top: 28, right: 8, bottom: 32, left: 48};
const bandwidth = (width - barMargins.left - barMargins.right) / years.length;
const peak = year_summary.reduce((a, b) => (b.variance > a.variance ? b : a));
const isFocus = (d) => pinnedYear == null || d.year === pinnedYear;

const barChart = Plot.plot({
  title: "Paid above the standard offer, by year",
  subtitle: `All retail suppliers, residential customers. Bars below zero are years when customers came out ahead.`,
  width,
  height: narrow ? 320 : 440,
  marginTop: barMargins.top,
  marginRight: barMargins.right,
  marginBottom: barMargins.bottom,
  marginLeft: barMargins.left,
  className: "custom-plot",
  style: {background: "transparent", fontSize: "13px", cursor: "pointer"},
  x: {label: null, padding: 0.18, tickFormat: (d) => (narrow ? (d % 2 === 0 ? `’${String(d).slice(2)}` : "") : String(d))},
  y: {label: null, grid: true, tickFormat: (d) => (d === 0 ? "$0" : `$${d / 1e6}M`)},
  marks: [
    Plot.gridY({stroke: C.rule, strokeOpacity: 1}),
    Plot.axisY({label: null, tickSize: 0, tickPadding: 6, tickFormat: (d) => (d === 0 ? "$0" : `$${d / 1e6}M`)}),
    Plot.axisX({label: null, tickSize: 0, tickPadding: 8, tickFormat: (d) => (narrow ? (d % 2 === 0 ? `’${String(d).slice(2)}` : "") : String(d))}),
    Plot.rectY(year_summary, {
      x: "year",
      y: "variance",
      fill: (d) =>
        d.variance < 0
          ? (isFocus(d) ? C.standard : C.fadedStandard)
          : (isFocus(d) ? C.overcharge : C.faded),
      title: (d) => `${d.year}: ${fmtM(d.variance)} ${d.variance < 0 ? "below" : "above"} the standard offer`
    }),
    Plot.ruleY([0], {stroke: C.ink}),
    narrow
      ? null
      : Plot.text(year_summary.filter((d) => d.variance >= 0), {
          x: "year",
          y: "variance",
          text: (d) => fmtM(d.variance),
          dy: -8,
          fontSize: 12,
          fill: (d) => (isFocus(d) ? C.ink : "#a7b0b8")
        }),
    narrow
      ? null
      : Plot.text(year_summary.filter((d) => d.variance < 0), {
          x: "year",
          y: 0,
          text: (d) => fmtM(d.variance),
          dy: -8,
          fontSize: 12,
          fill: (d) => (isFocus(d) ? C.standard : "#a7b0b8")
        }),
    narrow
      ? null
      : Plot.text([peak], {
          x: "year",
          y: "variance",
          text: () => "Electricity Maine sold 81% of retail kWh this year",
          dx: bandwidth * 0.41 + 10,
          dy: -2,
          textAnchor: "start",
          lineAnchor: "top",
          lineWidth: 14,
          fontSize: 13,
          fill: C.ink
        })
  ]
});

const yearPlotSvg = barChart.tagName === "FIGURE" ? barChart.querySelector("svg") : barChart;

function yearFromPointer(event) {
  const xScale = barChart.scale?.("x");
  const ctm = yearPlotSvg?.getScreenCTM?.();
  if (!xScale?.apply || !ctm) return null;
  const point = yearPlotSvg.createSVGPoint();
  point.x = event.clientX;
  point.y = event.clientY;
  const localX = point.matrixTransform(ctm.inverse()).x;
  const step = xScale.step ?? xScale.bandwidth ?? 0;
  let best = null;
  let bestDist = Infinity;
  for (const year of years) {
    const mid = xScale.apply(year) + (xScale.bandwidth ?? 0) / 2;
    const dist = Math.abs(localX - mid);
    if (dist < bestDist) {
      bestDist = dist;
      best = year;
    }
  }
  return step && bestDist > step / 2 ? null : best;
}

const onYearMove = (event) => setHoverYear(yearFromPointer(event));
const onYearLeave = () => setHoverYear(null);
const onYearClick = (event) => {
  const year = yearFromPointer(event);
  if (year != null) pinYear(year);
};
yearPlotSvg.addEventListener("pointermove", onYearMove);
yearPlotSvg.addEventListener("pointerleave", onYearLeave);
yearPlotSvg.addEventListener("click", onYearClick);
invalidation.then(() => {
  yearPlotSvg.removeEventListener("pointermove", onYearMove);
  yearPlotSvg.removeEventListener("pointerleave", onYearLeave);
  yearPlotSvg.removeEventListener("click", onYearClick);
});
```

<div class="chart chart-annual">${barChart}</div>
<p class="chart-note">How this is calculated: each supplier’s average residential price (revenue divided by kWh sold) is compared with that year’s standard offer, weighted by monthly residential demand.${width < 640 ? " In 2015, Electricity Maine sold 81% of retail kWh." : ""}</p>

<div>${yearPicker}</div>

```js
const focusRow = focusYear == null ? null : year_summary.find((d) => d.year === focusYear);
const readout = focusRow == null
  ? html`Showing all years, ${year_range}. Choose a year or point at a bar to see who charged the most that year.`
  : focusRow.variance < 0
    ? html`In ${focusYear}, retail supplier customers paid <strong>${fmtM(-focusRow.variance)}</strong> less than the standard offer.`
    : html`In ${focusYear}, retail supplier customers paid <strong>${fmtM(focusRow.variance)}</strong> more than the standard offer.`;
```

<p class="readout" aria-live="polite">${readout}</p>

```js
// Two-up layout matches the .chart-pair container query at 820px
const pairWidth = width >= 820 ? Math.floor((width - 48) / 2) : width;
const pairHeight = 420;
```

```js
// Top 10 suppliers: full range, or a single focused year
const utility_summary = Array.from(
  await (focusYear == null
    ? cost_db.sql`
        SELECT utility_name AS name, SUM(res_cost_variance) AS cost_variance
        FROM cost_db
        GROUP BY utility_name
        ORDER BY ABS(SUM(res_cost_variance)) DESC
        LIMIT 10
      `
    : cost_db.sql`
        SELECT utility_name AS name, SUM(res_cost_variance) AS cost_variance
        FROM cost_db
        WHERE year = ${focusYear}
        GROUP BY utility_name
        ORDER BY ABS(SUM(res_cost_variance)) DESC
        LIMIT 10
      `)
).map((d) => ({name: d.name, cost_variance: Number(d.cost_variance)}));

// Drop corporate suffixes, then wrap so names fit the left margin
function shortName(name) {
  return String(name)
    .replace(/,?\s+(Holdings,?\s+)?(LLC|Inc\.?|Inc)$/i, "")
    .replace(/,?\s+Holdings$/i, "")
    .trim();
}
function wrapLabel(text, maxChars = 20) {
  const lines = [];
  let current = "";
  for (const word of shortName(text).split(/\s+/)) {
    const next = current ? `${current} ${word}` : word;
    if (next.length > maxChars && current) {
      lines.push(current);
      current = word;
    } else {
      current = next;
    }
  }
  if (current) lines.push(current);
  return lines.join("\n");
}

const utilityChart = Plot.plot({
  title: "Who charged the most",
  subtitle: `Top 10 suppliers by amount paid above the standard offer, ${yearScopeLabel}`,
  className: "custom-plot",
  width: pairWidth,
  height: pairHeight,
  marginLeft: 150,
  marginRight: 64,
  marginTop: 8,
  marginBottom: 32,
  style: {background: "transparent", fontSize: "13px"},
  x: {label: null, tickFormat: (d) => (d === 0 ? "$0" : `$${d / 1e6}M`)},
  y: {label: null, domain: utility_summary.map((d) => d.name)},
  marks: [
    Plot.gridX({stroke: C.rule, strokeOpacity: 1, ticks: pairWidth < 480 ? 2 : 4}),
    Plot.axisX({label: null, ticks: pairWidth < 480 ? 2 : 4, tickSize: 0, tickFormat: (d) => (d === 0 ? "$0" : `$${d / 1e6}M`)}),
    Plot.axisY({label: null, tickSize: 0, tickPadding: 10, tickFormat: (d) => wrapLabel(d)}),
    Plot.barX(utility_summary, {
      x: "cost_variance",
      y: "name",
      fill: (d) => (d.cost_variance < 0 ? C.standard : C.overcharge),
      channels: {Supplier: (d) => shortName(d.name), "Above standard offer": (d) => fmtM(d.cost_variance)},
      tip: {format: {x: false, y: false, fill: false}}
    }),
    Plot.ruleX([0], {stroke: C.ink}),
    Plot.text(utility_summary, {
      x: "cost_variance",
      y: "name",
      text: (d) => fmtM(d.cost_variance),
      dx: 6,
      textAnchor: "start",
      fill: C.ink,
      fontSize: 12
    })
  ]
});

const utility = Generators.input(utilityChart);
```

```js
const supplierName = utility?.name ?? null;
const price_trends = Array.from(await cost_db.sql`
    SELECT * FROM
        (SELECT
            year::INTEGER AS year,
            AVG(kwh_rate) AS avg_price,
            'Retail supplier' AS category
        FROM cost_db
        WHERE utility_name = ${supplierName} OR ${supplierName ?? "all"} = 'all'
        GROUP BY year
        UNION ALL
        SELECT
            year::INTEGER AS year,
            AVG(weighted_standard_offer) AS avg_price,
            'Standard offer' AS category
        FROM cost_db
        GROUP BY year
    ) ORDER BY year
`).map((d) => ({year: Number(d.year), avg_price: Number(d.avg_price), category: d.category}));

const focusTrend = focusYear == null ? [] : price_trends.filter((d) => d.year === focusYear);
const fade = focusYear == null ? 1 : 0.35;

const lineChart = Plot.plot({
  title: "Retail supplier prices vs. the standard offer",
  subtitle: `Average price per kWh for ${supplierName ? shortName(supplierName) : "all retail suppliers"}. Point at a supplier to compare it.`,
  className: "custom-plot",
  width: pairWidth,
  height: pairHeight - 28,
  marginLeft: 48,
  marginRight: 78,
  marginTop: 16,
  marginBottom: 32,
  style: {background: "transparent", fontSize: "13px"},
  color: {legend: true, domain: ["Standard offer", "Retail supplier"], range: [C.standard, C.overcharge]},
  x: {label: null, tickFormat: (d) => String(d), ticks: pairWidth < 480 ? 4 : 7},
  y: {label: null, zero: true, tickFormat: (d) => `$${d.toFixed(2)}`},
  marks: [
    Plot.gridY({stroke: C.rule, strokeOpacity: 1}),
    Plot.ruleY([0], {stroke: C.ink}),
    Plot.axisY({label: null, tickSize: 0, tickPadding: 6, tickFormat: (d) => `$${d.toFixed(2)}`}),
    Plot.axisX({label: null, tickSize: 0, tickPadding: 8, tickFormat: (d) => String(d), ticks: pairWidth < 480 ? 4 : 7}),
    Plot.ruleX(focusYear == null ? [] : [focusYear], {stroke: C.ink, strokeWidth: 1, strokeDasharray: "3,3"}),
    Plot.line(price_trends, {x: "year", y: "avg_price", stroke: "category", strokeWidth: 2.5, strokeOpacity: fade}),
    Plot.dot(price_trends, {
      x: "year",
      y: "avg_price",
      fill: "category",
      r: 3,
      fillOpacity: fade,
      title: (d) => `${d.year}\n${d.category}: $${d.avg_price.toFixed(3)}/kWh`
    }),
    Plot.dot(focusTrend, {x: "year", y: "avg_price", fill: "category", r: 5.5, stroke: "#ffffff", strokeWidth: 1.5}),
    Plot.text(price_trends, Plot.selectLast({
      x: "year",
      y: "avg_price",
      z: "category",
      text: (d) => `$${d.avg_price.toFixed(2)}/kWh`,
      fill: "category",
      textAnchor: "start",
      dx: 8,
      fontSize: 12,
      fontWeight: 600
    }))
  ]
});

lineChartMount.replaceChildren(lineChart);
```

<div class="pair-wrap">
  <div class="chart-pair">
    <div class="chart chart-suppliers">${utilityChart}</div>
    <div class="chart chart-line">${lineChartMount}</div>
  </div>
</div>

<p class="chart-note">Some suppliers, such as Clearview Electric, sold electricity from renewable sources at a premium. In most cases, retail suppliers buy power from sources that match the regional mix of generation.</p>

## About the data

This project sources data from the U.S. Energy Information Administration and the Maine Public Utilities Commission. For details on the data pipeline and transformations, see the project’s [GitHub repository](https://github.com/darrenfishell/retail-electricity-ripoff).

This pipeline is a dramatic improvement over the Tableau Prep and manual data wrangling used for some of the very first analyses. Rebuilding this with more flexible code-first tools has long been on my list. As was rebuilding the core visualizations with Observable Plot instead of Tableau.

## Reporting background

The analysis provides context for a series of reporting I conducted for the Bangor Daily News and the Maine Monitor, both of which provided some important additional context for the data. Regulators have called attention to bad practices in the industry for many years, as has the state's public advocate, but the general trend continues of the retail market costing customers more.

The last time I reported on the subject for any outlet was 2020, for The Maine Monitor, when the forgone savings totaled $132 million. As of this writing (2026), it now totals ${formatted_total}.

> Maine Monitor: [The $132M electricity rip-off](https://themainemonitor.org/private-electricity-suppliers-cost-mainers-132-million-more-than-necessary/)

The total continues to astound me, but the context and methods of some prior reporting are just as important. Below are some key points and a list of stories (BDN paywall applies) that detail some of the important other trends regarding regulator complaints, lawsuits and deceptive marketing tactics. 

### The retail supplier response

Historically, the industry contends the analysis is not an apples-to-apples comparison with the standard offer, because they can offer electricity that, for example, has a greater share of renewable power or other attributes. 

However, each retail supplier is required to provide a disclosure statement of this power mix for the plans they provide and this, most often, matches exactly the mix in the standard offer, for the largest suppliers. Tim Schneider, the state's public advocate in 2016, said "The innovation that we’ve seen has been around customer acquisition, and not in the products that they’re offering."

For years, the biggest retail supplier in the state was quiet about this reporting and follow-up analysis by the Maine Public Utilities Commission that used the same methodology to make this comparison.

> BDN: [State confirms home power customers spent $77M they didn't need to](https://www.bangordailynews.com/2018/02/21/mainefocus/state-confirms-home-power-customers-spent-77m-they-didnt-need-to/)

But in 2019, one of Electricity Maine's co-founders said of the PUC report, "I don't think it's a valuable report." He proceeded in [a sworn deposition (pg. 131)](https://github.com/darrenfishell/darrenfishell.github.io/blob/master/public-docs/EMaine%20class%20action/clavet-deposition.pdf) to state that he did not know whether his company charged customers less than the standard offer, on average, in 2014 or 2015.

When the company entered the market in 2011, Clavet promised "We will always beat the standard offer. You’ll never, ever pay more than the standard offer, or we won’t be back." (Ironically, the literal headline of this [story in the Lewiston Sun Journal](https://perma.cc/W2U7-UFH7) was "Maine’s newest electricity suppliers seem too good to be true")

(The deposition was part of a class-action lawsuit that stemmed from my first stories on the topic.)

> BDN: [Ex-customers sue Electricity Maine for $35M, claim company defrauded thousands](https://www.bangordailynews.com/2016/11/18/news/ex-customers-sue-electricity-maine-for-35m-claim-company-defrauded-thousands/)

In 2016, Clavet and his partner Kevin Dean agreed to sell Electricity Maine to the Texas-based Spark Energy with an earnout provision that specifically incentivized them to sign up new customers [at a rate roughly 35 percent higher than the standard offer at the time](https://www.documentcloud.org/documents/2998320-Spark-Energy-purchase-agreement-for-Provider-Power/#document/p69/a313349).

“It was a little bit discouraging because, you know, to get anywhere really with it, you had to sell a lot of electricity at a pretty strong price compared to what the current market was to a fair number of customers using, you know, a method, which for us was mostly direct mail that yielded very few results,” [Clavet said](https://www.documentcloud.org/documents/6576657-Clavet-Trial-Testimony.html#document/p2/a540353).

While Clavet waffled on the price comparison during his 2019 deposition, I'd agree with the characterization that Electricity Maine charged and that Maine customers paid "a pretty strong price." 

The real kicker is, Dean and Clavet themselves paid a pretty strong price. As part of a personal lawsuit between the two former business partners, Dean stated in 2018 that the company had losses of over $14 million in 2015 and its operations throughout Northern New England "were in trouble." As noted in the very first chart above, Electricity Maine made up 81 percent of the market in that year.

> BDN: [Electricity company overcharged customers millions, but was still losing money](https://www.bangordailynews.com/2018/05/22/energy/while-electricity-maine-overcharged-customers-millions-it-was-still-losing-money/)

The initial batch of stories led to some [new state consumer protections regarding rate hikes for retail suppliers](https://www.bangordailynews.com/2017/05/16/news/new-limits-on-electricity-sellers-sent-to-lepage/), but customers continued to lose money to these companies at a steady clip. 

The [state's public advocate in 2023](https://wgme.com/news/local/public-advocate-maine-competitive-power-supply-market-cmp-central) said that the retail market (called "competitive suppliers" in state statute) has failed in its primary goal to lower rates and that it should be shut down.

### Poles, wires and bills vs. supply

One of the most important details about this story and this reporting is also one of the most boring: the utility companies that send out bills to customers don't actually sell you electricity. They do bill you, and they do maintain all of the infrastructure for billing you, but they are just processing the bill for the actual electricity supply, which is broken out on a bill. Bills do also include charges directly from the utility, for transmission and distribution and other costs ([sample CMP bill](https://www.cmpco.com/account/understandyourbill/sample-bill)). This was part of deregulation of Maine's electricity market in the early 2000s. 

But it wasn't until 2012 that any suppliers showed up to offer a real alternative to customers from the standard offer, which is also not supplied by the utilities. The standard offer is just a bulk deal that state regulators solicit bids on from other large regional suppliers on a regular basis (now annual).

At the time that the residential retail market started, the state bought this electricity over a rolling three-year period in the interest of isolating customers from large year-over-year fluctuations in the price. This method was part of the slow price response that created the opportunity for Electricity Maine. As electricity prices on the open market dipped in 2012, the standard offer still priced in contracts going back three years. 

Buying just for one year ahead, Electricity Maine was able to undercut the standard offer substantially and save customers $3 million. That was the only year that the market, as a whole, did this for residential customers.

Confusion around this separation is another key part of this story because the companies involved have consistently used this to their advantage in marketing themselves.

### Going door-to-door

Where Clavet said he and Dean had trouble acquiring customers with direct mail, their successor, Spark Energy, and other retail electric suppliers turned to other marketing tactics to get customers to sign up. 

In many cases, regulators faced complaints that these salespeople were either misrepresenting themselves as power company employees or letting the customers think as much. They could use this relationship two ways: channeling customers’ ire toward conversion to their power supply and also fueling that ire from confusion over how a power bill is broken out. 

> BDN: [Electricity sellers use Facebook to cash in on complaints about surging CMP bills](https://www.bangordailynews.com/2018/03/09/mainefocus/electricity-sellers-use-facebook-to-cash-in-on-complaints-about-surging-cmp-bills/)

In the story above, I found one case of a TV news interview with a landlord who touted the energy savings with one provider, Ambit. The landlord featured did not disclose that he was a sales consultant with the company, which was the only supplier at the time using a multi-level marketing structure for selling electricity in the state. 

Regulators separately fielded various complaints about electricity sellers posing as CMP auditors in order to have customers hand over a recent bill. Access to a customer bill would provide a salesperson for an electricity supplier all of the information they would need to sign up a new customer for the service. Of course, after the change, the customer would still receive their bills from the utility, but now with a higher price for their supply charge.

> BDN: [Electricity sellers allegedly posed as CMP auditors to poach customers](https://www.bangordailynews.com/2018/06/22/business/electricity-sellers-allegedly-posed-as-cmp-auditors-to-poach-customers/)

Unless they specifically scrutinized the supplier name on the bill, they could easily leave with ire toward the power company, an accessible and durable punching bag.

### Secondary markets

The growth of the retail market spawned still more confusion, as websites and services offering help navigating all of the different suppliers popped up across New England. In some cases, however, the purportedly independent information brokers had relationships themselves with electricity suppliers. 

> BDN: [New electricity shopping sites mislead customers, watchdog warns](https://www.bangordailynews.com/2018/07/24/mainefocus/new-electricity-shopping-sites-mislead-customers-watchdog-warns/)

Elin Katz, Connecticut's Consumer Counsel in 2018, said at the time "They’re just trying to sell you one of four suppliers who pay them."

### What's ahead

In March 2025, the newly appointed public advocate, Heather Sanborn, sought to get detailed geographic data from retail suppliers on the markets that they serve, hoping to understand demographic trends in those areas.

> Press Herald: [Maine’s public advocate seeks access to billing data from electricity suppliers](https://www.pressherald.com/2025/03/19/maines-advocate-seeks-access-to-billing-data-from-electricity-suppliers/)

The primary question is whether the companies are operating in disproportionately low-income areas. The Maine State Chamber of Commerce and representatives for retail suppliers oppose the request.
