# Cleaning log

Data pulled 2026-12-04T16:25:25.

## Rows pulled

- Processed Schedule E rows, House and Senate candidates, 2026 cycle: 83,479 from 1,061 committees
- Raw e-file feed rows from filings received in the last 7 days: 23,342 distinct transactions (46,684 rows returned across overlapping pages)

## Rows added and dropped at each step

Independent expenditures only. "All other committees" is every committee not named in committees.json.

| Step | Committee | Rows | Amount |
|---|---|---|---|
| 1a. E-file rows added (filings not yet in processed data) | All other committees | 20,138 | $753,641,168 |
| 1a. E-file rows added (filings not yet in processed data) | HMP | 912 | $163,947,550 |
| 1a. E-file rows added (filings not yet in processed data) | CLF | 369 | $123,866,891 |
| 1a. E-file rows added (filings not yet in processed data) | WinSenate | 194 | $114,981,554 |
| 1a. E-file rows added (filings not yet in processed data) | SLF | 355 | $104,420,870 |
| 1a. E-file rows added (filings not yet in processed data) | No Going Back PAC | 592 | $85,699,521 |
| 1a. E-file rows added (filings not yet in processed data) | Texas PAC | 21 | $50,320,569 |
| 1a. E-file rows added (filings not yet in processed data) | Safety & Affordability PAC | 70 | $46,992,679 |
| 1a. E-file rows added (filings not yet in processed data) | Texas Forever | 18 | $16,609,039 |
| 1a. E-file rows added (filings not yet in processed data) | MAGA Inc. | 41 | $7,805,000 |
| 1a. E-file rows added (filings not yet in processed data) | North Star | 20 | $4,155,159 |
| 1a. E-file rows added (filings not yet in processed data) | The Maine Standard | 5 | $3,117,460 |
| 1a. E-file rows added (filings not yet in processed data) | **All** | **22,735** | **$1,475,557,460** |
| 1b. E-file-only rows ignored (filing already superseded by an amendment) | All other committees | 322 | $10,762,458 |
| 1b. E-file-only rows ignored (filing already superseded by an amendment) | **All** | **322** | **$10,762,458** |
| 1c. Processed rows dropped (filing amended by a newer e-file-only filing) | CLF | 82 | $38,952,238 |
| 1c. Processed rows dropped (filing amended by a newer e-file-only filing) | All other committees | 996 | $34,598,872 |
| 1c. Processed rows dropped (filing amended by a newer e-file-only filing) | **All** | **1,078** | **$73,551,110** |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | All other committees | 4,248 | $218,069,446 |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | HMP | 304 | $35,042,403 |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | No Going Back PAC | 57 | $20,393,712 |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | **All** | **4,609** | **$273,505,561** |
| 3. Dropped: memo / memoed-subtotal rows | All other committees | 6,719 | $8,047,472,457 |
| 3. Dropped: memo / memoed-subtotal rows | HMP | 24 | $1,226,038 |
| 3. Dropped: memo / memoed-subtotal rows | North Star | 1 | $50,000 |
| 3. Dropped: memo / memoed-subtotal rows | WinSenate | 1 | $50,000 |
| 3. Dropped: memo / memoed-subtotal rows | SLF | 2 | $2,060 |
| 3. Dropped: memo / memoed-subtotal rows | **All** | **6,747** | **$8,048,800,554** |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | All other committees | 35,667 | $2,233,310,918 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | SLF | 847 | $352,650,468 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | No Going Back PAC | 1,749 | $273,507,360 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | Texas PAC | 56 | $181,850,225 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | WinSenate | 279 | $167,602,079 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | CLF | 526 | $138,029,798 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | HMP | 891 | $125,766,887 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | Safety & Affordability PAC | 100 | $63,209,520 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | MAGA Inc. | 149 | $44,096,873 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | North Star | 44 | $11,985,954 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | Texas Forever | 8 | $10,852,121 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | The Georgia Way | 9 | $7,120,071 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | Cornhusker Majority | 25 | $7,079,253 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | The Maine Standard | 15 | $6,796,637 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | **All** | **40,365** | **$3,623,858,164** |
| 4b. Dropped: notice duplicating a kept regular-report row (same race, amount and dates) | HMP | 239 | $100,114,583 |
| 4b. Dropped: notice duplicating a kept regular-report row (same race, amount and dates) | CLF | 227 | $57,294,175 |
| 4b. Dropped: notice duplicating a kept regular-report row (same race, amount and dates) | WinSenate | 13 | $13,783,584 |
| 4b. Dropped: notice duplicating a kept regular-report row (same race, amount and dates) | Texas Forever | 4 | $11,009,274 |
| 4b. Dropped: notice duplicating a kept regular-report row (same race, amount and dates) | **All** | **483** | **$182,201,616** |
| 5. Dropped: not 2026 general (convention) | All other committees | 8 | $1,227 |
| 5. Dropped: not 2026 general (convention) | **All** | **8** | **$1,227** |
| 5. Dropped: not 2026 general (general in another year) | All other committees | 479 | $1,001,120,128 |
| 5. Dropped: not 2026 general (general in another year) | HMP | 3 | $30,906 |
| 5. Dropped: not 2026 general (general in another year) | **All** | **482** | **$1,001,151,034** |
| 5. Dropped: not 2026 general (no or other code) | All other committees | 26 | $174,672 |
| 5. Dropped: not 2026 general (no or other code) | **All** | **26** | **$174,672** |
| 5. Dropped: not 2026 general (other) | All other committees | 12 | $1,000,391,966 |
| 5. Dropped: not 2026 general (other) | **All** | **12** | **$1,000,391,966** |
| 5. Dropped: not 2026 general (primary) | All other committees | 13,050 | $1,707,595,490 |
| 5. Dropped: not 2026 general (primary) | SLF | 83 | $6,844,268 |
| 5. Dropped: not 2026 general (primary) | North Star | 2 | $1,010,128 |
| 5. Dropped: not 2026 general (primary) | WinSenate | 4 | $617,896 |
| 5. Dropped: not 2026 general (primary) | CLF | 21 | $264,240 |
| 5. Dropped: not 2026 general (primary) | **All** | **13,160** | **$1,716,332,022** |
| 5. Dropped: not 2026 general (runoff) | All other committees | 707 | $64,258,400 |
| 5. Dropped: not 2026 general (runoff) | MAGA Inc. | 2 | $827,711 |
| 5. Dropped: not 2026 general (runoff) | **All** | **709** | **$65,086,111** |
| 5. Dropped: not 2026 general (special) | All other committees | 706 | $27,411,689 |
| 5. Dropped: not 2026 general (special) | MAGA Inc. | 33 | $1,708,262 |
| 5. Dropped: not 2026 general (special) | HMP | 6 | $930,876 |
| 5. Dropped: not 2026 general (special) | **All** | **745** | **$30,050,827** |

Final cleaned general-election independent expenditure rows: **37,167**, $2,759,009,519.

Coordinated party expenditure rows added (Schedule F): **1,947**, $359,621,763.
- NRCC filing 2039287: 213 Schedule F rows read from the raw filing because the API had not loaded them
- NRCC filing 2033415: 339 Schedule F rows read from the raw filing because the API had not loaded them
- NRCC filing 2058177: 487 Schedule F rows read from the raw filing because the API had not loaded them
- NRSC filing 2032982: 35 Schedule F rows read from the raw filing because the API had not loaded them
- NRSC filing 2057124: 25 Schedule F rows read from the raw filing because the API had not loaded them
- NRSC filing 2038496: 11 Schedule F rows read from the raw filing because the API had not loaded them
- DCCC filing 2033299: 139 Schedule F rows read from the raw filing because the API had not loaded them
- DCCC filing 2038977: 111 Schedule F rows read from the raw filing because the API had not loaded them
- DSCC filing 2038862: 61 Schedule F rows read from the raw filing because the API had not loaded them
- DSCC filing 2057577: 100 Schedule F rows read from the raw filing because the API had not loaded them
- DSCC filing 2033001: 164 Schedule F rows read from the raw filing because the API had not loaded them

Notice cut-off for the named committees (latest regular-report coverage end date): CLF 2026-10-14; SLF 2026-11-23; Texas PAC 2026-11-23; Cornhusker Majority 2026-11-23; The Maine Standard 2026-10-14; MAGA Inc. 2026-11-23; No Going Back PAC 2026-11-23; Safety & Affordability PAC 2026-11-23; HMP 2026-10-14; SMP 2026-10-14; WinSenate 2026-10-14; Texas Forever 2026-10-14; North Star 2026-10-14; The Georgia Way 2026-10-14. For all other committees the cut-off is the latest date among that committee's regular-report rows.

## Expenditures by other committees that could not be assigned to a party side

616 rows, $1,009,618,259. These are left out of the tables and charts.

| Race | Candidate | Party | Support/oppose | Rows | Amount |
|---|---|---|---|---|---|
| FL-SEN | BETTIS, SHAWN STEFAN | nan | S | 1 | $1,000,000,000 |
| OH-SEN | REDPATH, WILLIAM | LIB | S | 11 | $1,971,068 |
| OH-SEN | LEVY, GREGORY | IND | S | 12 | $1,185,557 |
| IA-SEN | LAEHN, THOMAS RAYMOND DR. | LIB | S | 24 | $943,089 |
| SC-SEN | HACKETT, MARK | nan | S | 18 | $608,461 |
| KS-SEN | GRAHAM, DAVID C. | LIB | S | 17 | $571,760 |
| VA-02 | BAKER, MATTHEW | IND | S | 19 | $301,980 |
| MI-04 | BARNETT, SHAFINA | GRE | S | 11 | $263,972 |
| KY-06 | BOWMAN, JAY | nan | S | 19 | $217,496 |
| IA-01 | BRIDGFORD, MICHAEL | IND | S | 19 | $198,877 |
| NV-02 | CHAPMAN, LYNN | IAP | S | 20 | $192,733 |
| WI-03 | PROVANCE, RUSTIN LEVEM | NNE | S | 13 | $187,777 |
| OH-10 | MCMASTERS, THOMAS | LIB | S | 20 | $181,602 |
| MN-SEN | WHITING, REBECCA | LIB | S | 13 | $174,786 |
| SC-01 | REESIDE, WILLIAM OLIVER JR. | LIB | S | 17 | $170,606 |
| IA-02 | STEWART, RICK | nan | S | 21 | $164,466 |
| CA-11 | CHAN, CONNIE | DEM | nan | 3 | $143,208 |
| TX-34 | ROYAL, CHRIS B. | LIB | S | 17 | $138,065 |
| NC-01 | BAILEY, TOM | LIB | S | 7 | $134,228 |
| MT-01 | SHEEDY, NICK | nan | S | 16 | $133,823 |
| OH-15 | BARRINGTON, BRENNAN | LIB | S | 13 | $117,625 |
| NH-SEN | LAPLANTE, EDMOND | RNC | S | 7 | $115,799 |
| IA-SEN | LAEHN, THOMAS | LIB | O | 1 | $101,120 |
| AZ-01 | ALPONTE, MONICA MARIA | LIB | S | 14 | $98,836 |
| NY-23 | LANGWORTHY, NICK | nan | S | 1 | $95,900 |

Plus 75 smaller groups totalling $1,205,425.

5 rows ($946,106) are dated after the current week; they are in the transaction file but not the weekly tables or charts.

## Reconciliation against FEC aggregates

The FEC's `/schedules/schedule_e/by_candidate/` aggregates and committee totals are built from regular reports only, so they stop at each committee's latest regular-report coverage end date and exclude 24/48-hour notices. The comparison below therefore uses the regular-report rows in this dataset, across all election types, for the named committees. Spending after the coverage end date, and spending by the other committees, has no FEC aggregate checked here.

| Committee | Regular-report rows here | FEC by_candidate total | Gap | FEC committee-total IEs (through) | Gap |
|---|---|---|---|---|---|
| CLF | $152,861,391 | $67,698,719 | +55.7% **(over 2%)** | $138,051,007 (2026-10-14) | +9.7% **(over 2%)** |
| NRCC | $0 | $0 | n/a | $0 (2026-11-23) | n/a |
| SLF | $277,680,443 | $172,580,172 | +37.8% **(over 2%)** | $352,658,785 (2026-11-23) | -21.3% **(over 2%)** |
| Texas PAC | $181,850,221 | $131,529,652 | +27.7% **(over 2%)** | $181,850,225 (2026-11-23) | -0.0% |
| Cornhusker Majority | $4,745,568 | $4,745,568 | +0.0% | $7,079,253 (2026-11-23) | -33.0% **(over 2%)** |
| The Maine Standard | $6,866,047 | $3,748,587 | +45.4% **(over 2%)** | $6,796,637 (2026-10-14) | +1.0% |
| NRSC | $0 | $0 | n/a | $0 (2026-11-23) | n/a |
| MAGA Inc. | $10,340,973 | $2,535,973 | +75.5% **(over 2%)** | $44,096,873 (2026-11-23) | -76.5% **(over 2%)** |
| No Going Back PAC | $273,507,157 | $187,566,523 | +31.4% **(over 2%)** | $273,507,360 (2026-11-23) | -0.0% |
| Safety & Affordability PAC | $63,209,512 | $16,216,833 | +74.3% **(over 2%)** | $63,209,520 (2026-11-23) | -0.0% |
| HMP | $209,545,239 | $44,661,964 | +78.7% **(over 2%)** | $118,107,483 (2026-10-14) | +43.6% **(over 2%)** |
| DCCC | $0 | $0 | n/a | $0 (2026-10-14) | n/a |
| SMP | $0 | $0 | n/a | $0 (2026-10-14) | n/a |
| WinSenate | $219,336,844 | $104,355,290 | +52.4% **(over 2%)** | $167,312,018 (2026-10-14) | +23.7% **(over 2%)** |
| Texas Forever | $18,722,249 | $2,113,210 | +88.7% **(over 2%)** | $10,852,121 (2026-10-14) | +42.0% **(over 2%)** |
| North Star | $11,465,705 | $7,310,546 | +36.2% **(over 2%)** | $11,933,434 (2026-10-14) | -3.9% **(over 2%)** |
| The Georgia Way | $6,058,657 | $6,058,657 | +0.0% | $7,080,603 (2026-10-14) | -14.4% **(over 2%)** |
| DSCC | $0 | $0 | n/a | $0 (2026-11-23) | n/a |

### Coordinated party expenditures

| Committee | Schedule F rows here (House and Senate) | FEC committee-total coordinated expenditures (through) | Gap |
|---|---|---|---|
| NRCC | $130,255,059 | $130,255,073 (2026-11-23) | -0.0% |
| NRSC | $100,766,103 | $100,766,118 (2026-11-23) | -0.0% |
| DCCC | $60,946,873 | $60,946,887 (2026-10-14) | -0.0% |
| DSCC | $67,653,728 | $67,653,739 (2026-11-23) | -0.0% |

### Per-race gaps over 2% (regular-report rows vs FEC by_candidate)

| Committee | Race | Regular-report rows here | FEC by_candidate |
|---|---|---|---|
| HMP | AK-AL | $2,182,730 | $607,154 |
| HMP | AZ-01 | $4,858,998 | $794,162 |
| HMP | AZ-02 | $957,549 | $0 |
| HMP | AZ-06 | $3,180,827 | $1,974,609 |
| HMP | CA-13 | $1,195,155 | $0 |
| HMP | CA-22 | $6,735,685 | $2,456,775 |
| HMP | CA-48 | $2,972,903 | $2,736,000 |
| HMP | CO-03 | $2,507,085 | $0 |
| HMP | CO-05 | $1,138,084 | $232,472 |
| HMP | CO-08 | $6,156,381 | $2,276,246 |
| HMP | FL-07 | $1,532,873 | $0 |
| HMP | FL-09 | $2,971,540 | $0 |
| HMP | FL-13 | $3,040,488 | $133,832 |
| HMP | FL-14 | $6,089,138 | $608,160 |
| HMP | FL-22 | $7,571,231 | $54,931 |
| HMP | FL-25 | $11,153,379 | $879,053 |
| HMP | FL-27 | $2,491,987 | $0 |
| HMP | IA-01 | $568,199 | $96,657 |
| HMP | IA-02 | $2,490,995 | $1,471,746 |
| HMP | IA-03 | $2,125,127 | $753,924 |
| HMP | IN-05 | $336,136 | $0 |
| HMP | KS-02 | $19,641 | $0 |
| HMP | KY-06 | $1,295,615 | $0 |
| HMP | ME-02 | $6,085,870 | $2,114,989 |
| HMP | MI-04 | $5,032,736 | $1,764,059 |
| HMP | MI-07 | $11,613,209 | $2,186,932 |
| HMP | MI-10 | $7,806,210 | $350,776 |
| HMP | MN-01 | $1,885,527 | $0 |
| HMP | MT-01 | $2,393,818 | $0 |
| HMP | NC-01 | $8,542,480 | $2,862,865 |
| HMP | NC-11 | $2,644,806 | $1,399,255 |
| HMP | NE-01 | $1,368,428 | $0 |
| HMP | NJ-07 | $2,377,841 | $0 |
| HMP | NM-02 | $805,579 | $204,000 |
| HMP | NY-03 | $864,610 | $0 |
| HMP | NY-04 | $363,588 | $0 |
| HMP | NY-17 | $1,758,611 | $473,783 |
| HMP | NY-21 | $1,482,254 | $0 |
| HMP | OH-01 | $27,510 | $0 |
| HMP | OH-07 | $3,531,851 | $0 |
| HMP | OH-09 | $4,433,436 | $1,916,560 |
| HMP | OH-10 | $2,879,704 | $0 |
| HMP | OH-15 | $1,893,734 | $173,470 |
| HMP | PA-01 | $6,140,868 | $422,451 |
| HMP | PA-07 | $4,911,254 | $586,541 |
| HMP | PA-08 | $3,471,789 | $1,231,378 |
| HMP | PA-10 | $2,361,472 | $765,555 |
| HMP | SC-01 | $1,593,434 | $0 |
| HMP | TX-15 | $5,280,581 | $1,860,298 |
| HMP | TX-23 | $1,765,200 | $0 |
| HMP | TX-28 | $3,135,079 | $645,473 |
| HMP | TX-34 | $8,491,916 | $2,892,888 |
| HMP | TX-35 | $3,461,594 | $39,392 |
| HMP | VA-01 | $5,717,003 | $1,743,334 |
| HMP | VA-02 | $4,208,265 | $1,307,847 |
| HMP | WA-03 | $5,438,618 | $472,336 |
| HMP | WI-01 | $3,288,770 | $0 |
| HMP | WI-03 | $6,570,379 | $1,847,153 |
| CLF | AK-AL | $673,000 | $0 |
| CLF | AR-02 | $172,500 | $0 |
| CLF | AZ-01 | $4,877,652 | $3,144,812 |
| CLF | AZ-06 | $4,927,889 | $2,276,828 |
| CLF | CA-13 | $3,786,034 | $2,823,287 |
| CLF | CA-22 | $7,302,385 | $3,712,430 |
| CLF | CO-08 | $6,116,323 | $3,719,482 |
| CLF | FL-07 | $170,500 | $0 |
| CLF | FL-09 | $838,936 | $0 |
| CLF | FL-14 | $4,402,385 | $1,430,344 |
| CLF | FL-16 | $170,500 | $0 |
| CLF | FL-22 | $1,577,180 | $0 |
| CLF | FL-25 | $11,170 | $0 |
| CLF | IA-02 | $2,501,195 | $0 |
| CLF | IA-03 | $4,224,737 | $2,252,301 |
| CLF | KY-06 | $500,206 | $0 |
| CLF | ME-02 | $5,184,362 | $2,240,689 |
| CLF | MI-04 | $2,869,924 | $0 |
| CLF | MI-07 | $7,495,120 | $2,772,860 |
| CLF | MI-10 | $11,024,204 | $2,659,833 |
| CLF | MN-01 | $170,500 | $0 |
| CLF | MO-02 | $741,729 | $0 |
| CLF | NC-01 | $8,830,899 | $3,905,714 |
| CLF | NM-02 | $4,221,640 | $1,867,098 |
| CLF | NV-02 | $170,500 | $0 |
| CLF | NY-17 | $7,796,630 | $3,086,233 |
| CLF | OH-07 | $3,404,652 | $1,126,781 |
| CLF | OH-09 | $4,536,289 | $2,906,425 |
| CLF | OH-10 | $170,500 | $0 |
| CLF | OH-15 | $170,500 | $0 |
| CLF | PA-01 | $4,308,250 | $0 |
| CLF | PA-07 | $5,881,916 | $2,310,916 |
| CLF | PA-08 | $5,324,062 | $2,364,142 |
| CLF | SC-01 | $1,300,500 | $0 |
| CLF | TN-05 | $120,500 | $0 |
| CLF | TN-09 | $120,500 | $0 |
| CLF | TX-09 | $168,500 | $0 |
| CLF | TX-15 | $1,469,094 | $0 |
| CLF | TX-32 | $170,500 | $0 |
| CLF | TX-34 | $5,465,689 | $3,142,538 |
| CLF | VA-01 | $1,142,670 | $0 |
| CLF | VA-02 | $3,920,733 | $1,662,892 |
| CLF | VA-05 | $120,500 | $0 |
| CLF | WA-03 | $4,744,563 | $2,602,385 |
| CLF | WA-05 | $120,500 | $0 |
| CLF | WI-01 | $2,131,123 | $0 |
| CLF | WI-03 | $3,455,031 | $1,834,010 |
| SLF | AK-SEN | $14,873,157 | $10,116,353 |
| SLF | IA-SEN | $39,790,695 | $23,893,257 |
| SLF | KS-SEN | $11,481,164 | $0 |
| SLF | LA-SEN | $169,509 | $0 |
| SLF | ME-SEN | $30,621,374 | $20,826,556 |
| SLF | MI-SEN | $38,992,558 | $27,836,252 |
| SLF | MS-SEN | $1,698,619 | $0 |
| SLF | NE-SEN | $8,070,971 | $256,667 |
| SLF | NH-SEN | $9,838,318 | $6,070,538 |
| SLF | OH-SEN | $71,171,694 | $42,560,048 |
| SLF | SC-SEN | $9,951,883 | $0 |
| WinSenate | AK-SEN | $3,580,237 | $2,534,965 |
| WinSenate | IA-SEN | $32,850,742 | $13,280,104 |
| WinSenate | KS-SEN | $10,748,653 | $0 |
| WinSenate | ME-SEN | $28,017,895 | $14,983,726 |
| WinSenate | MI-SEN | $33,506,324 | $15,894,897 |
| WinSenate | MS-SEN | $2,235,135 | $0 |
| WinSenate | NH-SEN | $13,799,921 | $9,290,526 |
| WinSenate | OH-SEN | $72,055,564 | $26,723,255 |
| WinSenate | SC-SEN | $752,331 | $0 |
| WinSenate | TX-SEN | $143,975 | $12,500 |
| MAGA Inc. | AK-AL | $15,000 | $0 |
| MAGA Inc. | AK-SEN | $20,000 | $0 |
| MAGA Inc. | IA-02 | $25,000 | $0 |
| MAGA Inc. | IA-03 | $25,000 | $0 |
| MAGA Inc. | IA-SEN | $35,000 | $0 |
| MAGA Inc. | KY-06 | $5,000 | $0 |
| MAGA Inc. | MI-10 | $25,000 | $0 |
| MAGA Inc. | MI-SEN | $30,000 | $0 |
| MAGA Inc. | MT-01 | $15,000 | $0 |
| MAGA Inc. | NC-01 | $200,000 | $0 |
| MAGA Inc. | NM-02 | $25,000 | $0 |
| MAGA Inc. | OH-SEN | $45,000 | $0 |
| MAGA Inc. | TN-09 | $5,000 | $0 |
| MAGA Inc. | TX-15 | $25,000 | $0 |
| MAGA Inc. | TX-34 | $25,000 | $0 |
| MAGA Inc. | TX-35 | $25,000 | $0 |
| MAGA Inc. | TX-SEN | $7,235,000 | $0 |
| MAGA Inc. | WA-05 | $25,000 | $0 |
| North Star | AK-SEN | $11,465,705 | $7,310,546 |
| Texas PAC | TX-SEN | $181,850,221 | $131,529,652 |
| No Going Back PAC | AK-AL | $1,272,929 | $283,110 |
| No Going Back PAC | AK-SEN | $9,507,306 | $9,018,297 |
| No Going Back PAC | AL-02 | $3,128,918 | $1,291,814 |
| No Going Back PAC | AZ-01 | $725,857 | $340,429 |
| No Going Back PAC | AZ-02 | $4,887,830 | $1,884,208 |
| No Going Back PAC | AZ-06 | $869,997 | $505,952 |
| No Going Back PAC | CO-03 | $793,025 | $629,858 |
| No Going Back PAC | CO-05 | $3,012,151 | $2,377,907 |
| No Going Back PAC | CO-08 | $1,726,736 | $1,406,067 |
| No Going Back PAC | FL-07 | $370,563 | $257,310 |
| No Going Back PAC | FL-09 | $1,082,843 | $326,208 |
| No Going Back PAC | FL-13 | $2,355,000 | $0 |
| No Going Back PAC | FL-14 | $12,695,782 | $6,577,601 |
| No Going Back PAC | FL-16 | $450,000 | $0 |
| No Going Back PAC | FL-22 | $9,880,178 | $4,099,000 |
| No Going Back PAC | FL-25 | $13,683,842 | $7,878,135 |
| No Going Back PAC | GA-SEN | $5,490,886 | $5,160,183 |
| No Going Back PAC | IA-02 | $4,527,278 | $3,807,680 |
| No Going Back PAC | IA-03 | $4,125,110 | $1,299,786 |
| No Going Back PAC | IA-SEN | $1,389,085 | $823,205 |
| No Going Back PAC | IN-05 | $1,233,331 | $0 |
| No Going Back PAC | KS-SEN | $2,451,000 | $0 |
| No Going Back PAC | KY-06 | $5,177,241 | $2,460,598 |
| No Going Back PAC | ME-02 | $560,020 | $159,308 |
| No Going Back PAC | MI-04 | $5,429,565 | $5,095,181 |
| No Going Back PAC | MI-07 | $917,303 | $229,361 |
| No Going Back PAC | MI-10 | $596,335 | $206,005 |
| No Going Back PAC | MI-SEN | $35,629,500 | $29,786,051 |
| No Going Back PAC | MN-01 | $1,350,000 | $0 |
| No Going Back PAC | MT-01 | $7,817,146 | $3,480,150 |
| No Going Back PAC | NC-01 | $542,214 | $505,628 |
| No Going Back PAC | NC-SEN | $10,387,988 | $9,937,252 |
| No Going Back PAC | NH-SEN | $14,218,162 | $11,821,652 |
| No Going Back PAC | NV-02 | $675,000 | $0 |
| No Going Back PAC | NY-17 | $662,378 | $274,070 |
| No Going Back PAC | OH-09 | $803,179 | $453,467 |
| No Going Back PAC | OH-10 | $726,537 | $371,454 |
| No Going Back PAC | OH-15 | $715,667 | $505,625 |
| No Going Back PAC | OH-SEN | $28,673,039 | $27,770,039 |
| No Going Back PAC | PA-07 | $667,324 | $331,557 |
| No Going Back PAC | PA-08 | $648,747 | $249,730 |
| No Going Back PAC | PA-10 | $6,122,303 | $2,329,704 |
| No Going Back PAC | SC-01 | $2,224,316 | $690,816 |
| No Going Back PAC | SC-SEN | $1,506,324 | $0 |
| No Going Back PAC | TX-09 | $1,297,468 | $738,734 |
| No Going Back PAC | TX-15 | $7,018,084 | $4,469,470 |
| No Going Back PAC | TX-23 | $1,804,616 | $535,718 |
| No Going Back PAC | TX-32 | $232,215 | $0 |
| No Going Back PAC | TX-34 | $4,893,209 | $2,593,726 |
| No Going Back PAC | TX-35 | $10,318,202 | $4,917,343 |
| No Going Back PAC | VA-01 | $383,360 | $301,370 |
| No Going Back PAC | VA-02 | $3,316,200 | $2,161,216 |
| No Going Back PAC | VA-05 | $458,071 | $211,386 |
| No Going Back PAC | WA-03 | $7,395,070 | $4,447,612 |
| No Going Back PAC | WI-01 | $2,236,027 | $532,110 |
| No Going Back PAC | WI-03 | $660,920 | $252,215 |
| Safety & Affordability PAC | AZ-01 | $9,416,407 | $3,759,166 |
| Safety & Affordability PAC | AZ-06 | $1,208,333 | $416,667 |
| Safety & Affordability PAC | CO-03 | $2,022,460 | $868,050 |
| Safety & Affordability PAC | CO-08 | $2,470,156 | $0 |
| Safety & Affordability PAC | ME-02 | $5,318,023 | $1,840,008 |
| Safety & Affordability PAC | MI-07 | $7,221,423 | $1,086,269 |
| Safety & Affordability PAC | MI-10 | $430,000 | $0 |
| Safety & Affordability PAC | NC-01 | $6,201,242 | $1,478,467 |
| Safety & Affordability PAC | NY-17 | $5,717,500 | $0 |
| Safety & Affordability PAC | NY-21 | $1,185,280 | $0 |
| Safety & Affordability PAC | OH-09 | $3,278,060 | $1,175,000 |
| Safety & Affordability PAC | OH-10 | $3,192,899 | $1,400,000 |
| Safety & Affordability PAC | OH-15 | $2,744,000 | $625,000 |
| Safety & Affordability PAC | PA-07 | $1,225,000 | $750,000 |
| Safety & Affordability PAC | PA-08 | $2,808,332 | $1,216,666 |
| Safety & Affordability PAC | TX-15 | $1,953,610 | $0 |
| Safety & Affordability PAC | TX-34 | $1,953,610 | $0 |
| Safety & Affordability PAC | WI-03 | $4,863,177 | $1,601,540 |
| The Maine Standard | ME-SEN | $6,866,047 | $3,748,587 |
| Texas Forever | TX-SEN | $18,722,249 | $2,113,210 |

## Rows moved to a different race

These rows were filed under a state or district that disagrees with the candidate's other filings, so they were moved to the candidate's race.

| Committee | Candidate | Reported as | Moved to | Rows | Amount |
|---|---|---|---|---|---|
| ACTIVATE AMERICA | CALVERT, KEN | CA-41 | CA-40 | 9 | $3,516 |
| ACTIVATE AMERICA | KIM, YOUNG | CA-39 | CA-40 | 1 | $1,732 |
| ACTIVATE AMERICA | VALADAO, DAVID | CA-21 | CA-22 | 6 | $2,987 |
| BLACK VOTERS MATTER ACTION PAC | COLOM, SCOTT | NE-SEN | MS-SEN | 1 | $115,000 |
| CITIZENS FOR A MORE AFFORDABLE FLORIDA | MOSKOWITZ, JARED | FL-23 | FL-25 | 2 | $67,658 |
| CLUB FOR GROWTH PAC | MIGUEZ, BLAKE | LA-05 | LA-06 | 2 | $4,017 |
| DCCC | MOSKOWITZ, JARED | FL-23 | FL-25 | 6 | $2,785,000 |
| FREEDOM CAUCUS FUND | BOEBERT, LAUREN | CO-03 | CO-04 | 15 | $389,581 |
| FREEDOM CAUCUS FUND | LAUBACHER, EILEEN | CO-03 | CO-04 | 2 | $154,028 |
| FUTURE PENNSYLVANIA PAC | COGNETTI, PAIGE | PA-07 | PA-08 | 1 | $141 |
| INDIGO PAC | GRAY, ADAM | OH-09 | CA-13 | 1 | $95 |
| LATINOS FOR CONSERVATIVE VALUES | CAMMACK, KAT | FL-13 | FL-03 | 2 | $30,870 |
| LATINOS FOR CONSERVATIVE VALUES | PAULINA LUNA, ANNA | FL-03 | FL-13 | 1 | $3,000 |
| LGBTQ CONNECTION PAC | HARDING, BRINKER | NE-06 | NE-02 | 37 | $56,756 |
| MAHA PAC | KILEY, KEVIN | CA-03 | CA-06 | 7 | $49,922 |
| NATIONAL ASSOCIATION OF REALTORS POLITICAL ACTION COMMITTEE | KILEY, KEVIN REP. | CA-03 | CA-06 | 3 | $68,057 |
| NEBRASKA APPLESEED ACTION FUND | OSBORN, DAN | NB-SEN | NE-SEN | 2 | $31,680 |
| NEBRASKA APPLESEED ACTION FUND | POWELL, DENISE | NB-02 | NE-02 | 4 | $66,680 |
| NEIGHBOR VOICES PAC | MOSKOWITZ, JARED | FL-27 | FL-25 | 1 | $120 |
| NRCC | "HURD", "JEFFREY" | CO-08 | CO-03 | 1 | $300,000 |
| OHIO CITIZEN ACTION | LANDSMAN, GREG | OH-15 | OH-01 | 1 | $4,692 |
| OUR HERITAGE MATTERS | GRAHAM, DARLINE | KS-SEN | SC-SEN | 2 | $37,334 |
| OUR HERITAGE MATTERS | GRAHAM, DAVID C. | KY-SEN | KS-SEN | 1 | $14,654 |
| OUR HERITAGE MATTERS | GROO, TRAVIS | NC-01 | NC-11 | 1 | $641 |
| OUR HERITAGE MATTERS | MACKENZIE, RYAN EDWARD | PW-07 | PA-07 | 1 | $0 |
| OUR HERITAGE MATTERS | MARSHALL, ROGER W | KY-SEN | KS-SEN | 1 | $16,934 |
| OUR HERITAGE MATTERS | MITCHELL, JOE | CO-05 | IA-02 | 1 | $9,925 |
| OUR HERITAGE MATTERS | REESIDE, WILLIAM OLIVER JR. | RI-01 | SC-01 | 1 | $0 |
| PROGRESSIVE TURNOUT PROJECT | MOSKOWITZ, JARED | FL-23 | FL-25 | 3 | $240,667 |
| PROTECT LIBERTY PAC | EVANS, GABE | CO-04 | CO-08 | 2 | $40,000 |
| STRATEGIC MAJORITY PAC | FITZPATRICK, BRIAN | CA-22 | PA-01 | 1 | $22,910 |
| THE CONSERVATIVE CAUCUS DBA AMERICANS FOR CONSTITUTIONAL LIBERTY | ASKAR, CASEY | FL-19 | FL-22 | 1 | $11,705 |
| THE CONSERVATIVE CAUCUS DBA AMERICANS FOR CONSTITUTIONAL LIBERTY | BALDACCI, JOHN ELIAS | IA-03 | ME-02 | 4 | $11,787 |
| THE CONSERVATIVE CAUCUS DBA AMERICANS FOR CONSTITUTIONAL LIBERTY | EL-SAYED, ABDUL | MN-SEN | MI-SEN | 1 | $1 |
| THE CONSERVATIVE CAUCUS DBA AMERICANS FOR CONSTITUTIONAL LIBERTY | GARRIOTT, SARAH TRONE | CA-13 | IA-03 | 4 | $11,787 |
| THE CONSERVATIVE CAUCUS DBA AMERICANS FOR CONSTITUTIONAL LIBERTY | GRAY, ADAM C. | ME-02 | CA-13 | 4 | $11,787 |
| THE CONSERVATIVE CAUCUS DBA AMERICANS FOR CONSTITUTIONAL LIBERTY | KIGGANS, JENNIFER | FL-22 | VA-02 | 1 | $14,000 |
| THE CONSERVATIVE CAUCUS DBA AMERICANS FOR CONSTITUTIONAL LIBERTY | KIGGANS, JENNIFER | VA-97 | VA-02 | 1 | $2,000 |
| THE CONSERVATIVE CAUCUS DBA AMERICANS FOR CONSTITUTIONAL LIBERTY | MANZUR, KARISHMA | NC-SEN | NH-SEN | 2 | $166 |
| THE CONSERVATIVE CAUCUS DBA AMERICANS FOR CONSTITUTIONAL LIBERTY | OSBORN, DAN | NV-SEN | NE-SEN | 1 | $92 |
| THE CONSERVATIVE CAUCUS DBA AMERICANS FOR CONSTITUTIONAL LIBERTY | PAPPAS, CHRIS | NC-SEN | NH-SEN | 2 | $166 |
| THE CONSERVATIVE CAUCUS DBA AMERICANS FOR CONSTITUTIONAL LIBERTY | POINDEXTER, BRIAN | TX-07 | OH-07 | 1 | $2,600 |
| TOGETHER WE ELECT PAC | JACKSON, TROY DALE | MP-SEN | ME-SEN | 1 | $10 |
| VOTERS OF TOMORROW PAC | PERRIELLO, THOMAS STUART PRICE | CA-22 | VA-05 | 1 | $128 |
| VOTERS OF TOMORROW PAC | PERRIELLO, THOMAS STUART PRICE | MT-01 | VA-05 | 1 | $857 |
| VOTERS OF TOMORROW PAC | VILLEGAS, RANDY | CA-48 | CA-22 | 1 | $138 |
| WILDERNESS ACTION, INC. | STAUBER, PETER ALLEN | MD-08 | MN-08 | 2 | $400 |

## Expenditures not mapped to a race

7 general-election rows, $12,000,000,300, had no usable state or House district. Largest:

| Committee | Candidate | Office | State | District | Amount | Date | Filing |
|---|---|---|---|---|---|---|---|
| nan | BETTIS, SHAWN STEFAN | H | FL | nan | $9,000,000,000 | 2026-04-03 | 1957531 |
| nan | BETTIS, SHAWN STEFAN | H | CA | nan | $1,000,000,000 | 2026-05-15 | 1975315 |
| nan | BETTIS, SHAWN STEFAN | H | CA | nan | $1,000,000,000 | 2026-05-14 | 1975235 |
| nan | BETTIS, SHAWN STEFAN | H | FL | nan | $1,000,000,000 | 2026-04-22 | 1970917 |
| nan | BETTIS, SHAWN STEFAN | H | CA | nan | $100 | 2026-05-26 | 1979441 |
| nan | BETTIS, SHAWN STEFAN | H | FL | nan | $100 | 2026-07-06 | 1989236 |
| nan | BETTIS, SHAWN STEFAN | H | nan | nan | $100 | 2026-06-25 | 1986763 |

## Most recent transaction per spender

| Spender | Latest date in cleaned data | Latest filing received | Rows | Total |
|---|---|---|---|---|
| CLF | 2026-11-01 | 2026-12-03 | 621 | $180,282,675 |
| NRCC | 2026-11-05 | n/a | 1,106 | $130,255,059 |
| SLF | 2026-11-03 | 2026-12-03 | 629 | $270,836,175 |
| Texas PAC | 2026-10-27 | 2026-12-03 | 56 | $181,850,221 |
| Cornhusker Majority | 2026-10-05 | 2026-10-15 | 15 | $4,745,568 |
| The Maine Standard | 2026-10-28 | 2026-12-03 | 15 | $9,983,509 |
| NRSC | 2026-11-02 | n/a | 138 | $100,766,103 |
| MAGA Inc. | 2026-10-28 | 2026-12-03 | 41 | $7,805,000 |
| No Going Back PAC | 2026-11-03 | 2026-12-03 | 1,749 | $273,507,157 |
| Safety & Affordability PAC | 2026-10-30 | 2026-12-03 | 100 | $63,209,512 |
| Other R | 2026-12-03 | 2026-12-04 | 9,091 | $501,450,212 |
| HMP | 2026-11-02 | 2026-12-03 | 1,718 | $265,588,029 |
| DCCC | 2026-10-13 | n/a | 345 | $60,946,873 |
| SMP | no general-election spending | n/a | 0 | $0 |
| WinSenate | 2026-11-03 | 2026-12-03 | 538 | $319,694,637 |
| Texas Forever | 2026-10-28 | 2026-12-03 | 34 | $24,322,016 |
| North Star | 2026-10-30 | 2026-12-03 | 62 | $14,608,224 |
| The Georgia Way | 2026-09-29 | 2026-10-15 | 7 | $6,058,657 |
| DSCC | 2026-11-23 | n/a | 358 | $67,653,728 |
| Other D | 2026-11-26 | 2026-12-04 | 22,486 | $634,121,820 |
