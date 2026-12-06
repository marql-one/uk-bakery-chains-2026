# UK bakery chains with two or more shops, December 2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24858288.svg)](https://doi.org/10.5281/zenodo.24858288)

Archived version with a permanent DOI: https://doi.org/10.5281/zenodo.24858288

A count of every bakery chain in the United Kingdom that runs two or more shops, with each chain's shop count checked against the Food Standards Agency food hygiene register. Snapshot date: 3 December 2026.

Headline figures: 585 chains running 6,944 shops. 400 of the chains have two to four shops (1,049 shops between them). Greggs, with 2,739 shops, accounts for about four in ten of all chain bakery shops.

Full write-up, interactive map and discussion: https://marql.one/blog/uk-bakery-chains-2026

## Files

| File | Rows | What it holds |
|---|---|---|
| `uk-bakery-chains-2026-5plus.csv` | 185 | One row per chain with five or more shops |
| `uk-bakery-chains-2026-size-bands.csv` | 8 | Number of chains and shops by chain size, all 585 chains |
| `uk-bakery-chains-2026-regions.csv` | 12 | Chains and chain shops by UK nation and English region |

Chains with two to four shops are published as totals only (in the size-band and regional files), not by name. Most are small family businesses.

### uk-bakery-chains-2026-5plus.csv

| Column | Meaning |
|---|---|
| `brand` | Trading name of the chain |
| `shops` | Number of shops trading on 3 December 2026 |
| `shops_display` | The figure as printed in the study. A range (for example `47–59`) or `14+` marks a chain whose sources disagree |
| `type` | Bakery; Bakery café; Cakes and patisserie; Cookies, doughnuts and pretzels; Food-to-go bakery |
| `main_region` | Region holding most of the chain's shops. `UK-wide` where the chain is in four or more regions and no region holds half its shops |
| `status` | `trading` or `administration` |
| `confidence` | `high`: brand list and register agree. `medium`: small differences resolved in favour of the brand's own list. `low`: sources disagree, figure printed as a range |
| `fsa_premises_matched` | How many of the chain's premises were found in the FSA register. Can be lower than `shops` (new shops not yet inspected, concessions registered under a host business) |
| `source_url` | The brand's own shop list or website, where it has one |

### uk-bakery-chains-2026-size-bands.csv

`shops_per_chain`, `chains`, `shops`. Bands: 2, 3, 4, 5-9, 10-19, 20-49, 50-99, 100+. The rows sum to 585 chains and 6,944 shops.

### uk-bakery-chains-2026-regions.csv

| Column | Meaning |
|---|---|
| `region` | UK nation or English region (ITL1) |
| `population_mid_2025` | ONS mid-2025 population estimate |
| `chains_based` | Chains (any size, two or more shops) whose largest share of shops is in this region. Ten chains could not be placed, so the column sums to 575 |
| `chains_2_to_4_shops_based` | Of those, chains with two to four shops |
| `shops_of_chains_2_to_4_based` | Shops run by those small chains |
| `chain_shops_fsa_matched` | Shops of all chains, located through the FSA register, in this region |
| `chain_shops_fsa_matched_excl_greggs` | The same, without Greggs |
| `chain_shops_per_100k` | `chain_shops_fsa_matched` per 100,000 people |
| `chain_shops_per_100k_excl_greggs` | The same, without Greggs |

Regional shop figures count only premises matched in the FSA register, so they sum to less than 6,944.

## Method

1. **Candidates.** Places listed as bakeries in Apple Maps (23,469) and premises in the FSA food hygiene register (613,513) were grouped by trading name. Every name appearing on two or more premises became a candidate. Apple Maps was used only to find candidate names; no Apple Maps data is included in these files.
2. **One chain, one owner.** Almost 2,000 candidate names were checked by hand against the brand's own shop list, social media, Companies House, annual reports and trade press. Two shops with the same name count as one chain only where a source shows a single owner. Removed: businesses sharing a name but not an owner, franchisee companies of a larger brand, production-only bakeries, vans, market stalls, home bakers and closed shops. A franchise network under one brand counts as one chain.
3. **One number per chain.** Where the brand's current list and the register agree, the number is exact. Where they disagree, the brand's own figure is used and the study prints a range. This applies to 34 of the 185 larger chains. For 50 of the 400 small chains the evidence of a single owner is thin but judged sufficient.
4. **Unresolved.** 220 candidate names, mostly company names with no shop, website or press coverage, could not be resolved and are not counted. The true total may be slightly higher than 585.

## Limitations

- The count is of shops, not production. A bake-off outlet counts the same as a bakery that makes its own dough.
- Food-to-go chains built around baked goods (Greggs, for example) are included.
- Single-shop bakeries are out of scope.
- Shop counts change weekly. Treat any single figure as accurate to within a shop or two.
- For comparison, ONS UK Business Counts (2026) record 4,465 local units under SIC 47240 (retail sale of bread, cakes and confectionery), fewer than the chains in this dataset run. Many bakeries are registered under café or takeaway codes.

## Sources

- Food Standards Agency, Food Hygiene Rating Scheme open data, downloaded November to December 2026. https://ratings.food.gov.uk/open-data
- ONS, UK Business Counts, local units by SIC 2007, 2026 (via Nomis). https://www.nomisweb.co.uk/
- ONS, mid-2025 population estimates (Nomis dataset NM_2002_1).
- Brand shop lists, Companies House records, company reports and UK bakery trade press, read 3 December 2026.

## Licence

This dataset is released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0).

It contains public sector information licensed under the Open Government Licence v3.0 (Food Standards Agency and Office for National Statistics). https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/

## Citation

marql; Tronin, M. (2026). *UK bakery chains with two or more shops, December 2026* (Version 1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24858288

## Corrections

If a chain is missing or its shop count is wrong, please open an issue in this repository or get in touch through the study page. Corrections will be released as a new version.

## Also from marql

[bakery-skills](https://github.com/marql-one/bakery-skills): free Agent Skills for bakeries. The first one, till-tidy, folds the eat-in, take-out, hot and cold copies of each product on a UK till into one line, giving true sales per product, shop and day.
