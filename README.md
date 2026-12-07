# spacebly UK Flexible Office Price Index

What a desk in flexible office space is quoted at each month, city by city, across the UK. The figures come from prices operators publish themselves on [spacebly](https://spacebly.com), not from a survey. Free to use under CC BY 4.0.

**Latest month:** December 2026 (snapshot captured 1 December 2026)
**Live index:** https://spacebly.com/price-index
**Paper and dataset on Zenodo:** https://doi.org/10.5281/zenodo.24950495
**Also on Kaggle:** https://www.kaggle.com/datasets/ytosko/uk-flexible-office-price-index-spacebly

## December 2026 at a glance

All figures are asking rates in £ per desk per month, excluding VAT.

| Scope | Median | Middle half (25th to 75th percentile) | Buildings | Quoted rates | Confidence |
|---|---|---|---|---|---|
| UK (national) | £419 | £250 to £650 | 670 | 3,022 | robust |
| London | £450 | £263 to £676 | 582 | 2,705 | robust |
| Birmingham | £390 | £349 to £420 | 10 | 36 | indicative |
| Bristol | £280 | £220 to £336 | 16 | 45 | indicative |
| Manchester | £250 | £225 to £378 | 21 | 111 | indicative |

Source: `data/2026-12/spacebly-price-index-2026-12.csv`. Indicative figures rest on fewer buildings, so read them as a guide.

## Read this before comparing months

On 16 November 2026 spacebly removed every listing price it couldn't trace to the operator's own price feed, web page or a written record from the operator. December 2026 is the first snapshot taken after that rule applied, so the sample changed sharply between November and December. Compare later months with December 2026. Don't compare December with August to November 2026.

## What's in this repository

| Path | What it is |
|---|---|
| `data/2026-12/spacebly-price-index-2026-12.csv` | The December 2026 snapshot as published at spacebly.com/price-index.csv |
| `data/2026-12/spacebly-price-index-2026-12.json` | The same snapshot as published at spacebly.com/price-index.json |
| `data/series/spacebly-price-index-series.csv` | National and London figures for every month since August 2026, each with the frozen monthly page it came from |
| `paper/spacebly-price-index-2026-12-paper.pdf` | The method and results paper, also on Zenodo |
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
| `desks` | As exported by the site. In the December 2026 file it equals `quoted_rates`. |
| `confidence` | `robust`, `indicative` or `insufficient` (thresholds below) |
| `published` | `true` if the figures appear on the site |
| `p25_gbp`, `median_gbp`, `p75_gbp` | 25th, 50th and 75th percentiles, £ per desk per month excluding VAT. Blank when the confidence is `insufficient`. |
| `min_gbp`, `max_gbp` | Lowest and highest observation after cleaning |
| `segment` | `all`, a team size band such as `team:6-10`, or a named area such as `area:soho` |

**London areas table** (after the `# London areas` line): one row per London postcode area with at least 13 priced buildings. Columns: `area`, `postcode`, `slug`, `median_gbp`, `p25_gbp`, `p75_gbp`, `buildings`, `period`. These postcode areas and the named `area:` segments in the main table are two different groupings with different boundaries, so similar names can show different figures.

## How the figures are built

- A building counts only if it's approved and visible on spacebly.com, sits in the UK and has at least one suite with a monthly desk rate quoted in pounds.
- A building joins a city by its recorded city, or else by distance to the city centre: 32 km for London, 15 to 20 km elsewhere.
- Each suite gives one observation: its lowest quoted monthly rate per desk.
- Values below £50 or above £5,000 a desk a month are dropped as data entry errors.
- Percentiles use linear interpolation. The national figure pools every published city.
- A figure is **robust** with at least 30 buildings and 100 quoted rates. It's **indicative** with 10 to 29 buildings and at least 30 rates. Anything less is **insufficient**: those rows show only counts, minimum and maximum.
- A snapshot is captured on the 1st of each month and frozen. Every month keeps its own page, for example https://spacebly.com/price-index/2026-12.

These are asking rates. Deals are often agreed below them. What a price includes (meeting rooms, parking, service charge) varies by operator. The full method is at https://spacebly.com/price-index/methodology.

## Licence and credit

Data and paper: [CC BY 4.0](LICENSE). Please credit **spacebly UK Flexible Office Price Index** with a link to https://spacebly.com/price-index.

To cite the December 2026 release:

> Sarkar, S., Dudley, P. and Dudley, L. (2026). *Asking rates for flexible office desks in UK cities, December 2026: method, results and dataset.* Zenodo. https://doi.org/10.5281/zenodo.24950495

## Updates and contact

A new month is added early each month, after the snapshot is frozen on the 1st. Questions or corrections: hello@spacebly.com.

spacebly is a flexible workspace marketplace based in London. It's free for businesses. spacebly is striving to be the first complete 0% flexible workspace platform globally.

Seek Re Tech Ltd t/a spacebly, company number 16637534.
