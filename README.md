# AI Training Pay Index

What AI training platforms list as hourly pay for their open roles (rating model answers, writing expert examples,
checking code, medical and legal review), by platform and by field. Monthly editions, measured from public job posts.

Published by [AI Work Central](https://aiworkcentral.com), which reads the public job lists of most of the AI training
platforms it covers once a day and adds a few roles of Alignerr and Turing by hand. The platforms of each edition are
listed on the page. The page with charts, the method and the full notes: **https://aiworkcentral.com/pay-index**

Archived with a DOI on Zenodo (all editions, always the latest version): https://doi.org/10.5281/zenodo.24636241 . November 2026 edition: https://doi.org/10.5281/zenodo.25053062

The median listed hourly rate of each edition, with the number of rates behind it, is the `all` line of `pay-index.csv`; the page shows the same figures.

## Files

| File | What it holds |
|---|---|
| `data/pay-index.csv` | The current edition: all platforms, by platform, by field, open to the EU or not, and platform by field |
| `data/pay-index-transparency.csv` | For each platform: open roles, how many list any pay, how many list an hourly USD rate |
| `data/editions/YYYY-MM.csv` | One file per monthly edition |

Columns of `pay-index.csv`: `edition, as_of, section, name, field, open_roles, hourly_usd_rates, p25_usd, median_usd, p75_usd`.
`hourly_usd_rates` is the number of listed hourly rates behind the figures. A platform line with fewer than 5 rates keeps
its counts and leaves the quartiles empty.

## How the numbers are made

- Listed pay, not earnings: each posting counts at the midpoint of the hourly range it lists, or its single figure; a
  posting that says "up to $X" counts at X.
- A role a platform posts once per country counts once.
- A range a platform puts on almost all of its roles (not the pay of any one role) is left out of the medians.
- Hourly rates in USD only; per-task, yearly and other currencies are counted separately on the page.
- Two platforms (Mercor and Terac) are left out of every figure, totals included, because their terms of use name
  benchmarking or aggregation.

## Licence and how to cite

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reuse, chart or republish freely with credit:

> AI Work Central, AI Training Pay Index, <edition>, https://aiworkcentral.com/pay-index

The licence covers these figures. Platform names belong to their owners and are not licensed.

## Updates

A GitHub Action copies the files from aiworkcentral.com every Monday and keeps each monthly edition. Questions or
corrections: hello@aiworkcentral.com
