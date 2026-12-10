---
license: cc-by-4.0
pretty_name: AI Training Pay Index (AI Work Central)
language:
  - en
tags:
  - ai-training
  - data-annotation
  - rlhf
  - pay
  - labor-market
size_categories:
  - n<1K
configs:
  - config_name: pay_index
    data_files: pay-index.csv
  - config_name: transparency
    data_files: pay-index-transparency.csv
  - config_name: editions
    data_files: editions/*.csv
---

# AI Training Pay Index (AI Work Central)

What AI training platforms list as hourly pay for their open roles (rating model answers, writing expert examples,
checking code, medical and legal review), by platform, by field, by language and by platform type. Monthly editions,
measured from public job posts.

Published by [AI Work Central](https://aiworkcentral.com), which reads the public job lists of most of the AI training
platforms it covers once a day and adds a few roles of Alignerr and Turing by hand. The platforms of each edition are
listed on the page. The page with charts, the method and the full notes: **https://aiworkcentral.com/pay-index**

These are listed rates, not earnings. A posting says what a platform offers; hours, task speed and review outcomes
change what people are paid.

## How to cite

AI Work Central (2026). *AI Training Pay Index, November 2026 edition (figures as of 2026-11-30)* [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.25053062

- All editions, always the latest version (concept DOI): https://doi.org/10.5281/zenodo.24636241
- October 2026 edition: https://doi.org/10.5281/zenodo.24636242
- Method: https://aiworkcentral.com/pay-index

Short form: AI Work Central, AI Training Pay Index, November 2026 edition (figures as of 2026-11-30),
https://aiworkcentral.com/pay-index/2026-11. Derived figures licensed CC BY 4.0.

## Latest closed edition: November 2026

The roles open on 30 November 2026 (frozen on 1 December 2026, never edited since):

| Group | Median listed | Middle half | Rates (of open roles) |
|---|---|---|---|
| All platforms | $41.25/hr | $21.60 to $80.62 | 1,216 of 2,323 |
| Specialist fields (law, medicine, coding, STEM, finance), excluding Meridial | $75 | $50 to $100 | 552 of 650 |
| Generalist field, excluding Meridial | $45 | $23 to $77.50 | 193 of 280 |

20 platforms read, 16 of them with at least one listed hourly USD rate that day. Every row, platform by platform and
field by field: `editions/2026-11.csv` (byte for byte https://aiworkcentral.com/pay-index/2026-11.csv). October 2026:
median $40 from 1,164 rates, `editions/2026-10.csv`.

## Files

| File | What it holds |
|---|---|
| `pay-index.csv` | The current edition: all platforms, by platform, by field, open to the EU or not, platform by field, and from November 2026 by language and by platform type |
| `pay-index-transparency.csv` | For each platform: open roles, how many list any pay, how many list an hourly USD rate |
| `editions/YYYY-MM.csv` | One file per monthly edition, frozen |

Columns of `pay-index.csv` and of each edition: `edition, as_of, section, name, field, open_roles, hourly_usd_rates, p25_usd, median_usd, p75_usd`.
`section` is `all`, `platform`, `field`, `open_to_eu`, `platform_field`, `language`, `platform_type` or `headline`.
`hourly_usd_rates` is the number of listed hourly rates behind the figures. A platform line with fewer than 5 rates keeps
its counts and leaves the quartiles empty; platform and field pairs with fewer than 5 rates are left out.

## How the numbers are made

- Listed pay, not earnings: each posting counts at the midpoint of the hourly range it lists, or its single figure; a
  posting that says "up to $X" counts at X.
- A role a platform posts once per country counts once.
- A range a platform puts on at least a quarter of its hourly roles (not the pay of any one role) is left out of the medians (in
  November: Meridial and Rise Data Labs, 539 roles).
- Hourly rates in USD only; per-task, yearly and other currencies are counted separately on the page.
- By language: a role counts in every language its posting names. By platform type: from each platform's own open roles
  in the edition (at least half in the specialist fields, or in the Languages field; otherwise mixed).
- Terac is left out of every figure, totals included, because its terms of use name benchmarking or aggregation.
  Mercor is not read, because its terms forbid automated reading.

Full method and limits: https://aiworkcentral.com/pay-index

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reuse, chart or republish freely with credit. The licence
covers these figures (medians, quartiles, counts and percentages). Job posting text is not in these files and is not
licensed here. Platform names belong to their owners and are used only to identify them.

## Updates

A GitHub Action copies the files from aiworkcentral.com every Monday and keeps each monthly edition. The Zenodo record
gets a new version with each closed edition. Questions or corrections: hello@aiworkcentral.com

Mirror of https://github.com/MarcoCotas/ai-training-pay-index, which updates every Monday from aiworkcentral.com.
