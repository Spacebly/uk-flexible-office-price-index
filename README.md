# spacebly UK Flexible Office Price Index

What a desk in flexible office space is quoted at each month, city by city, across the UK. The figures come from prices operators publish themselves on [spacebly](https://spacebly.com), not from a survey. Free to use under CC BY 4.0.

**Latest month:** January 2027 (snapshot captured 1 January 2027)
**Live index:** https://spacebly.com/price-index
**Paper and dataset on Zenodo:** https://doi.org/10.5281/zenodo.25876305
**Also on Kaggle:** https://www.kaggle.com/datasets/ytosko/uk-flexible-office-price-index-spacebly

## January 2027 at a glance

All figures are asking rates in £ per desk per month, excluding VAT.

| Scope | Median | Middle half (25th to 75th percentile) | Buildings | Quoted rates | Confidence |
|---|---|---|---|---|---|
| UK (national) | £432 | £264 to £676 | 729 | 3,277 | robust |
| London | £467 | £275 to £720 | 627 | 2,870 | robust |
| Birmingham | £390 | £355 to £420 | 13 | 65 | indicative |
| Manchester | £331 | £225 to £458 | 24 | 141 | indicative |
| Bristol | £278 | £205 to £339 | 18 | 50 | indicative |

Source: `data/2027-01/spacebly-price-index-2027-01.csv`. Indicative figures rest on fewer buildings, so read them as a guide.

## Read this before comparing months

**January 2027 and December 2026:** January's UK median (£432) is higher than December's (£419), but the set of buildings changed. Without the 81 London buildings that joined, January's UK median is £399. December's individual rates weren't kept, so there's no like for like figure. Don't read the difference as a price rise.

**Before December 2026:** on 31 October 2026 suites marked as occupied and buildings on hold stopped counting. On 16 November 2026 spacebly removed listing prices it couldn't trace to the operator's own feed, web page or a written record. Don't compare August to November 2026 with later months.

**Corrections to December 2026:** the figures stand as published. The December paper left out the 31 October rule change and said every price was traceable, when up to 106 of its 3,022 rates may not have been. The January paper lists all the corrections.

## What's in this repository

| Path | What it is |
|---|---|
| `data/2027-01/` | The January 2027 snapshot (CSV and JSON) as published on spacebly.com |
| `data/2026-12/spacebly-price-index-2026-12.csv` | The December 2026 snapshot as published at spacebly.com/price-index.csv |
| `data/2026-12/spacebly-price-index-2026-12.json` | The same snapshot as published at spacebly.com/price-index.json |
| `data/series/spacebly-price-index-series.csv` | National and London figures for every month since August 2026, each with the frozen monthly page it came from |
| `paper/spacebly-price-index-2027-01-paper.pdf` | The January 2027 paper, with corrections to December 2026 |
| `paper/spacebly-price-index-2026-12-paper.pdf` | The December 2026 paper. Read it with January's corrections |
| `SHA256SUMS.txt` | Checksums for every data file and the paper |
| `CITATION.cff` | How to cite the index |

Each month gets its own folder under `data/`. Files are kept exactly as published, so their checksums match the Zenodo copies.

## The monthly CSV

The first comment line carries the licence. The file then holds two tables.

**Main table:** one row per city, London team size band and named London area.

| Column | Meaning |
|---|---|
| `period` | Snapshot month, `YYYY-MM` |
| `city` | `UK (national)` or the city hub |
| `buildings` | Buildings with at least one qualifying suite |
| `quoted_rates` | Qualifying observations. Each suite counts once. |
| `desks` | As exported by the site. It equals `quoted_rates`. |
| `confidence` | `robust`, `indicative` or `insufficient` (thresholds below) |
| `published` | `true` if the figures appear on the site |
| `p25_gbp`, `median_gbp`, `p75_gbp` | 25th, 50th and 75th percentiles, £ per desk per month excluding VAT. Blank when the confidence is `insufficient`. |
| `min_gbp`, `max_gbp` | Lowest and highest observation after cleaning |
| `segment` | `all`, a team size band such as `team:6-10`, or a named area such as `area:soho` |

**London areas table** (after the `# London areas` line): one row per London postcode area with at least 10 priced buildings. Columns: `area`, `postcode`, `slug`, `median_gbp`, `p25_gbp`, `p75_gbp`, `buildings`, `period`. These postcode areas and the named `area:` segments in the main table are two different groupings with different boundaries, so similar names can show different figures.

## How the figures are built

- A building counts only if it's approved and visible on spacebly.com, sits in the UK and has at least one suite with a monthly desk rate quoted in pounds.
- A building joins a city by its recorded city, or else by distance to the city centre: 32 km for London, 15 to 20 km elsewhere.
- Each suite gives one observation: its lowest quoted monthly rate per desk.
- Values below £50 or above £5,000 a desk a month are dropped as data entry errors.
- Percentiles use linear interpolation. The national figure pools all ten city hubs, including those too small to publish. A few buildings with no priced suite count once at their own desk rate. Occupied suites and our own test listings don't count.
- A figure is **robust** with at least 30 buildings and 100 quoted rates. It's **indicative** with 10 to 29 buildings and at least 30 rates. Anything less is **insufficient**: those rows show only counts, minimum and maximum.
- A snapshot is captured on the 1st of each month and frozen. Every month keeps its own page, for example https://spacebly.com/price-index/2027-01.

These are asking rates. Deals are often agreed below them. What a price includes (meeting rooms, parking, service charge) varies by operator. The full method is at https://spacebly.com/price-index/methodology.

## Licence and credit

Data and paper: [CC BY 4.0](LICENSE). Please credit **spacebly UK Flexible Office Price Index** with a link to https://spacebly.com/price-index.

To cite the January 2027 release:

> Sarkar, S., Dudley, P. and Dudley, L. (2027). *Asking rates for flexible office desks in UK cities, January 2027: method, results and corrections to December 2026.* Zenodo. https://doi.org/10.5281/zenodo.25876305

## Updates and contact

A new month is added early each month, after the snapshot is frozen on the 1st. Questions or corrections: hello@spacebly.com.

spacebly is a flexible workspace marketplace based in London. It's free for businesses. spacebly is striving to be the first complete 0% flexible workspace platform globally.

Seek Re Tech Ltd t/a spacebly, company number 16637534.
