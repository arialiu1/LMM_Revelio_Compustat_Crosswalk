# U.S. Parent–Subsidiary Bridge: Crosswalk between Compustat and Revelio Labs data

This data provides a company relationship crosswalk that associates each Revelio Labs company with its U.S. ultimate parent firm in Compustat each year from 2000 to 2025.

A Revelio company (`rcid`) is an employer record, and many subsidiaries, in the U.S. and abroad, have records of their own. A firm (`gvkey`) is a Compustat consolidated parent: its financial statements cover its majority-owned subsidiaries. Company relationships change with corporate events, so a company's parent can change from year to year.

## Data

|          |                                                                                       |
| -------- | ------------------------------------------------------------------------------------- |
| Version  | December 11, 2026                                                                     |
| Unit     | Compustat firm (U.S. ultimate parent) × Revelio entity (can be a subsidiary, an intermediate parent or the ultimate parent) × year |
| Files    | [`LMM_Revelio_Compustat_Crosswalk_December2026.dta.zip`](https://github.com/arialiu1/LMM_Revelio_Compustat_Crosswalk/raw/main/LMM_Revelio_Compustat_Crosswalk_December2026.dta.zip) (Stata, with variable labels)                   |
|          | [`LMM_Revelio_Compustat_Crosswalk_December2026.csv.zip`](https://github.com/arialiu1/LMM_Revelio_Compustat_Crosswalk/raw/main/LMM_Revelio_Compustat_Crosswalk_December2026.csv.zip) (identical contents)                            |

**If you use the data, please cite this paper: Liu, Aria, Ma, Yueran and Minni, Virginia (2026), "Corporate Bureaucracy", as the data source. Thank you.**

## Variables

| Variable                | Definition                                                                     |
| ----------------------- | ------------------------------------------------------------------------------ |
| `year`                  | Calendar year; a relationship counts if it is active on December 31            |
| `gvkey`                 | Compustat gvkey of the ultimate parent (a number, no leading zeros)            |
| `ultimate_parent_name`  | Compustat's latest name (`conm`) of the ultimate parent                        |
| `ultimate_parent_rcid`  | Revelio company ID of the ultimate parent record                               |
| `ultimate_parent_cik`   | SEC Central Index Key of the ultimate parent, from Compustat (a number)          |
| `ultimate_parent_cusip` | First 8 digits of the ultimate parent's CUSIP, from Compustat                  |
| `subsidiary_name`       | Revelio's latest name for the company                                          |
| `subsidiary_rcid`       | Revelio company ID; each parent record also appears as its own subsidiary      |

## Input data

| Input                                               | Vintage               |
| --------------------------------------------------- | --------------------- |
| Revelio Labs company mapping, from WRDS             | November 27, 2026     |
| Revelio Labs academic subsidiary structure files    | November 2026 vintage |
| Compustat North America annual fundamentals, from WRDS | November 27, 2026  |

## Why not use Revelio's off-the-shelf company mapping files

One may not want to use Revelio's off-the-shelf company mapping for several reasons:

1. **Current parent in every year.** The company mapping gives each company its current parent. For example, it puts Continental Airlines under United Airlines Holdings before their 2010 merger.
2. **Missing gvkeys.** Many parent records carry a CUSIP or a CIK but no gvkey, so a merge on gvkey misses them. For example, Dell Technologies' record carries no gvkey.
3. **New holding companies.** A reorganization starts a new parent record. For example, Alphabet's record starts in October 2015, while Compustat keeps Google's earlier years under Alphabet's gvkey.
4. **Old records.** A firm's years before a merger or a rename can stay on an old record with no gvkey. For example, Motorola Solutions' years before its 2011 rename stay on the record of Motorola, Inc.
5. **Deals dated inaccurately occasionally.** In a few cases, a relationship in the subsidiary files starts before the deal behind it. For example, Historic TW, a Time Warner company, sits under Warner Bros. Discovery from 1993, while Discovery acquired WarnerMedia in 2022.
6. **Holders that are not firms.** The subsidiary files place some listed firms under an investment firm, a family or a government. For example, Hertz sits under Knighthead Capital Management.
7. ...

## Construction steps

1. **Firms.** Compustat firm-years of firms incorporated in the U.S. (`fic` = USA, `indfmt` = INDL, `datafmt` = STD, `consol` = C) with total assets reported. The year is the calendar year of `datadate`.
2. **Parents.** Revelio companies headquartered in the U.S. with a gvkey, CUSIP or CIK, and the companies under them, including internationally headquartered ones, on December 31 of each year, by the subsidiary files' dates. A company that changes parent on December 31 counts for the new one.
3. **Identifier links.** A firm-year takes the parent record that carries its gvkey that year, else its CUSIP, else its CIK, plus any other record that carries one of them. An identifier on two parents in a year is not used. When one parent record matches two firms in a year, it goes to the firm matched by the better identifier (gvkey, then CUSIP, then CIK), then to the larger firm. For example, FedEx Corp.'s record carries FedEx's gvkey and the CIK of its subsidiary Federal Express, a separate firm in Compustat, so it goes to FedEx.
4. **Rule-based links.** Three rules fill years that the identifier links miss:
   - **Reorganizations.** A new holding company takes the companies of the parent it replaced, in the years before it existed. For example, Alphabet takes Google's companies in 2002–2014.
   - **Holders that are not firms.** When Revelio places a firm's own record under an investment firm, a family or a government, that record becomes the parent, with the companies under it.
   - **The firm's own record.** In years when the firm's own Revelio record would otherwise be missing, it still counts for the firm, by itself.
5. **Checked links.** A short list, checked by hand, covers two cases the rules miss:
   - **Old records.** It links an old record to the firm whose history Compustat keeps under its gvkey. For example, it counts Walgreen Co.'s record for Walgreens Boots Alliance in 2000–2013.
   - **Ownership dates.** It adjusts relationships whose dates in Revelio's subsidiary files differ from the deal dates. For example, it puts Historic TW under Time Warner, then AT&T, before 2022.
6. **U.S. parents only.** A firm whose Revelio record sits under a holder headquartered outside the U.S. has a foreign ultimate parent, so the crosswalk leaves it out in those years. For example, T-Mobile US is left out, since Revelio places it under Deutsche Telekom.

## How to use the data

Each row links three IDs in a year: a Revelio company (`subsidiary_rcid`) → its ultimate parent record in Revelio (`ultimate_parent_rcid`) → that parent's Compustat firm (`gvkey`).

1. **Revelio company → Compustat firm: `subsidiary_rcid` → `gvkey`.** It can be merged with `rcid` in Revelio data by `year` to give the `gvkey` of the company's U.S. ultimate parent firm. A company with no U.S. parent firm that year has no match.
2. **Compustat firm → Revelio entity: `gvkey` → `ultimate_parent_rcid`.** Sometimes a firm has two or more ultimate parents in Revelio in the same year, such as ExxonMobil (Exxonmobil Corp. and ExxonMobil Holdings Corp.).
3. **Revelio's parent fields.** Revelio's own data gives the current parent in every year instead of the historical ones. To avoid conflicts, one might want to drop those original fields (ID, name, etc.) before merging with Revelio products, such as individual positions.
4. **Years.** A year is the calendar year of the Compustat fiscal year end (`datadate`), not `fyear`.

## Contact

Please contact Aria Liu (aria.liu.phd@anderson.ucla.edu) for any questions regarding the data.
