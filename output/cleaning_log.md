# Cleaning log

Data pulled 2026-12-23T14:26:09.

## Rows pulled

- Processed Schedule E rows, House and Senate candidates, 2026 cycle: 84,396 from 1,063 committees
- Raw e-file feed rows from filings received in the last 7 days: 1,348 distinct transactions (1,348 rows returned across overlapping pages)

## Rows added and dropped at each step

Independent expenditures only. "All other committees" is every committee not named in committees.json.

| Step | Committee | Rows | Amount |
|---|---|---|---|
| 1a. E-file rows added (filings not yet in processed data) | HMP | 892 | $125,228,360 |
| 1a. E-file rows added (filings not yet in processed data) | All other committees | 384 | $10,033,377 |
| 1a. E-file rows added (filings not yet in processed data) | Cornhusker Majority | 15 | $4,745,563 |
| 1a. E-file rows added (filings not yet in processed data) | **All** | **1,291** | **$140,007,300** |
| 1b. E-file-only rows ignored (filing already superseded by an amendment) | All other committees | 20 | $4,734,182 |
| 1b. E-file-only rows ignored (filing already superseded by an amendment) | **All** | **20** | **$4,734,182** |
| 1c. Processed rows dropped (filing amended by a newer e-file-only filing) | HMP | 424 | $45,861,944 |
| 1c. Processed rows dropped (filing amended by a newer e-file-only filing) | All other committees | 83 | $6,108,348 |
| 1c. Processed rows dropped (filing amended by a newer e-file-only filing) | Cornhusker Majority | 15 | $4,745,568 |
| 1c. Processed rows dropped (filing amended by a newer e-file-only filing) | **All** | **522** | **$56,715,860** |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | All other committees | 4,435 | $223,937,741 |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | CLF | 83 | $39,006,145 |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | HMP | 304 | $35,042,403 |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | No Going Back PAC | 57 | $20,393,712 |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | **All** | **4,879** | **$318,380,001** |
| 3. Dropped: memo / memoed-subtotal rows | All other committees | 3,853 | $8,031,166,384 |
| 3. Dropped: memo / memoed-subtotal rows | HMP | 283 | $7,711,321 |
| 3. Dropped: memo / memoed-subtotal rows | North Star | 1 | $50,000 |
| 3. Dropped: memo / memoed-subtotal rows | WinSenate | 1 | $50,000 |
| 3. Dropped: memo / memoed-subtotal rows | SLF | 2 | $2,060 |
| 3. Dropped: memo / memoed-subtotal rows | **All** | **4,140** | **$8,038,979,765** |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | All other committees | 20,765 | $1,297,992,816 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | SLF | 847 | $352,650,468 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | HMP | 1,536 | $282,886,042 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | WinSenate | 463 | $282,361,352 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | No Going Back PAC | 1,749 | $273,507,360 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | CLF | 816 | $223,009,516 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | Texas PAC | 56 | $181,850,225 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | Safety & Affordability PAC | 100 | $63,209,520 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | MAGA Inc. | 149 | $44,096,873 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | Texas Forever | 26 | $27,461,162 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | North Star | 63 | $16,138,600 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | The Maine Standard | 20 | $9,914,100 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | The Georgia Way | 9 | $7,120,071 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | Cornhusker Majority | 25 | $7,079,253 |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | **All** | **26,624** | **$3,069,277,358** |
| 5. Dropped: not 2026 general (convention) | All other committees | 8 | $1,227 |
| 5. Dropped: not 2026 general (convention) | **All** | **8** | **$1,227** |
| 5. Dropped: not 2026 general (general in another year) | All other committees | 483 | $1,001,330,228 |
| 5. Dropped: not 2026 general (general in another year) | HMP | 3 | $30,906 |
| 5. Dropped: not 2026 general (general in another year) | **All** | **486** | **$1,001,361,134** |
| 5. Dropped: not 2026 general (no or other code) | All other committees | 7 | $55,689 |
| 5. Dropped: not 2026 general (no or other code) | **All** | **7** | **$55,689** |
| 5. Dropped: not 2026 general (other) | All other committees | 37 | $1,001,310,058 |
| 5. Dropped: not 2026 general (other) | **All** | **37** | **$1,001,310,058** |
| 5. Dropped: not 2026 general (primary) | All other committees | 13,077 | $1,708,246,379 |
| 5. Dropped: not 2026 general (primary) | SLF | 83 | $6,844,268 |
| 5. Dropped: not 2026 general (primary) | North Star | 2 | $1,010,128 |
| 5. Dropped: not 2026 general (primary) | WinSenate | 4 | $617,896 |
| 5. Dropped: not 2026 general (primary) | CLF | 21 | $264,240 |
| 5. Dropped: not 2026 general (primary) | **All** | **13,187** | **$1,716,982,911** |
| 5. Dropped: not 2026 general (runoff) | All other committees | 767 | $64,479,362 |
| 5. Dropped: not 2026 general (runoff) | MAGA Inc. | 2 | $827,711 |
| 5. Dropped: not 2026 general (runoff) | CLF | 4 | $400,000 |
| 5. Dropped: not 2026 general (runoff) | **All** | **773** | **$65,707,073** |
| 5. Dropped: not 2026 general (special) | All other committees | 713 | $27,512,208 |
| 5. Dropped: not 2026 general (special) | MAGA Inc. | 33 | $1,708,262 |
| 5. Dropped: not 2026 general (special) | HMP | 6 | $930,876 |
| 5. Dropped: not 2026 general (special) | **All** | **752** | **$30,151,346** |

Final cleaned general-election independent expenditure rows: **33,687**, $2,252,125,166.

Coordinated party expenditure rows added (Schedule F): **2,248**, $394,922,179.
- NRCC filing 2033415: 339 Schedule F rows read from the raw filing because the API had not loaded them
- NRCC filing 2058177: 487 Schedule F rows read from the raw filing because the API had not loaded them
- NRCC filing 2039287: 213 Schedule F rows read from the raw filing because the API had not loaded them
- NRSC filing 2057124: 25 Schedule F rows read from the raw filing because the API had not loaded them
- NRSC filing 2038496: 11 Schedule F rows read from the raw filing because the API had not loaded them
- NRSC filing 2032982: 35 Schedule F rows read from the raw filing because the API had not loaded them
- DCCC filing 2059875: 111 Schedule F rows read from the raw filing because the API had not loaded them
- DCCC filing 2058432: 303 Schedule F rows read from the raw filing because the API had not loaded them
- DCCC filing 2033299: 139 Schedule F rows read from the raw filing because the API had not loaded them
- DSCC filing 2038862: 61 Schedule F rows read from the raw filing because the API had not loaded them
- DSCC filing 2057577: 100 Schedule F rows read from the raw filing because the API had not loaded them
- DSCC filing 2033001: 164 Schedule F rows read from the raw filing because the API had not loaded them

Notice cut-off for the named committees (latest regular-report coverage end date): CLF 2026-11-23; SLF 2026-11-23; Texas PAC 2026-11-23; Cornhusker Majority 2026-11-23; The Maine Standard 2026-11-23; MAGA Inc. 2026-11-23; No Going Back PAC 2026-11-23; Safety & Affordability PAC 2026-11-23; HMP 2026-11-23; SMP 2026-11-23; WinSenate 2026-11-23; Texas Forever 2026-11-23; North Star 2026-11-23; The Georgia Way 2026-11-23. For all other committees the cut-off is the latest date among that committee's regular-report rows.

## Expenditures by other committees that could not be assigned to a party side

578 rows, $1,010,258,604. These are left out of the tables and charts.

| Race | Candidate | Party | Support/oppose | Rows | Amount |
|---|---|---|---|---|---|
| FL-SEN | BETTIS, SHAWN STEFAN | nan | S | 1 | $1,000,000,000 |
| OH-SEN | REDPATH, WILLIAM | LIB | S | 11 | $1,971,068 |
| OH-SEN | LEVY, GREGORY LEE | IND | S | 15 | $1,763,982 |
| IA-SEN | LAEHN, THOMAS RAYMOND DR. | LIB | S | 24 | $943,098 |
| SC-SEN | HACKETT, MARK | nan | S | 18 | $608,468 |
| KS-SEN | GRAHAM, DAVID C. | LIB | S | 18 | $606,261 |
| VA-02 | BAKER, MATTHEW | IND | S | 19 | $301,988 |
| MI-04 | BARNETT, SHAFINA CHE | GRE | S | 11 | $263,974 |
| KY-06 | BOWMAN, JAY | nan | S | 19 | $217,505 |
| IA-01 | BRIDGFORD, MICHAEL | IND | S | 19 | $198,883 |
| NV-02 | CHAPMAN, LYNN | IAP | S | 19 | $192,742 |
| WI-03 | PROVANCE, RUSTIN LEVEM | NNE | S | 13 | $187,782 |
| OH-10 | MCMASTERS, THOMAS | LIB | S | 20 | $181,610 |
| MN-SEN | WHITING, REBECCA | LIB | S | 13 | $174,790 |
| SC-01 | REESIDE, WILLIAM OLIVER JR. | LIB | S | 16 | $163,889 |
| IA-02 | STEWART, RICK | nan | S | 20 | $163,585 |
| TX-34 | ROYAL, CHRIS B. | LIB | S | 17 | $138,211 |
| NC-01 | BAILEY, TOM | LIB | S | 7 | $134,232 |
| MT-01 | SHEEDY, NICK | nan | S | 16 | $133,902 |
| LA-SEN | DAVIS, JAMIE | nan | S | 1 | $128,619 |
| OH-15 | BARRINGTON, BRENNAN | LIB | S | 13 | $117,632 |
| NH-SEN | LAPLANTE, EDMOND | RNC | S | 7 | $115,799 |
| IA-SEN | LAEHN, THOMAS DR. | LIB | O | 1 | $101,120 |
| AZ-01 | ALPONTE, MONICA MARIA | LIB | S | 14 | $98,844 |
| NY-23 | LANGWORTHY, NICK | nan | S | 1 | $95,900 |

Plus 61 smaller groups totalling $1,254,719.

5 rows ($946,106) are dated after the current week; they are in the transaction file but not the weekly tables or charts.

## Reconciliation against FEC aggregates

The FEC's `/schedules/schedule_e/by_candidate/` aggregates and committee totals are built from regular reports only, so they stop at each committee's latest regular-report coverage end date and exclude 24/48-hour notices. The comparison below therefore uses the regular-report rows in this dataset, across all election types, for the named committees. Spending after the coverage end date, and spending by the other committees, has no FEC aggregate checked here.

| Committee | Regular-report rows here | FEC by_candidate total | Gap | FEC committee-total IEs (through) | Gap |
|---|---|---|---|---|---|
| CLF | $67,898,719 | $67,698,719 | +0.3% | $223,013,725 (2026-11-23) | -69.6% **(over 2%)** |
| NRCC | $0 | $0 | n/a | $0 (2026-11-23) | n/a |
| SLF | $173,259,573 | $172,580,172 | +0.4% | $352,658,785 (2026-11-23) | -50.9% **(over 2%)** |
| Texas PAC | $131,529,652 | $131,529,652 | +0.0% | $181,850,225 (2026-11-23) | -27.7% **(over 2%)** |
| Cornhusker Majority | $4,745,563 | $4,745,568 | -0.0% | $7,079,253 (2026-11-23) | -33.0% **(over 2%)** |
| The Maine Standard | $3,748,587 | $3,748,587 | +0.0% | $9,914,100 (2026-11-23) | -62.2% **(over 2%)** |
| NRSC | $0 | $0 | n/a | $0 (2026-11-23) | n/a |
| MAGA Inc. | $36,291,873 | $36,181,395 | +0.3% | $44,096,873 (2026-11-23) | -17.7% **(over 2%)** |
| No Going Back PAC | $187,807,636 | $187,566,523 | +0.1% | $273,507,360 (2026-11-23) | -31.3% **(over 2%)** |
| Safety & Affordability PAC | $16,216,833 | $16,216,833 | +0.0% | $63,209,520 (2026-11-23) | -74.3% **(over 2%)** |
| HMP | $118,478,821 | $44,661,964 | +62.3% **(over 2%)** | $281,936,446 (2026-11-23) | -58.0% **(over 2%)** |
| DCCC | $0 | $0 | n/a | $0 (2026-11-23) | n/a |
| SMP | $0 | $0 | n/a | $0 (2026-11-23) | n/a |
| WinSenate | $104,355,290 | $104,355,290 | -0.0% | $282,293,607 (2026-11-23) | -63.0% **(over 2%)** |
| Texas Forever | $2,113,210 | $2,113,210 | +0.0% | $27,461,162 (2026-11-23) | -92.3% **(over 2%)** |
| North Star | $7,310,546 | $7,310,546 | +0.0% | $16,088,600 (2026-11-23) | -54.6% **(over 2%)** |
| The Georgia Way | $6,058,657 | $6,058,657 | +0.0% | $7,080,603 (2026-11-23) | -14.4% **(over 2%)** |
| DSCC | $0 | $0 | n/a | $0 (2026-11-23) | n/a |

### Coordinated party expenditures

| Committee | Schedule F rows here (House and Senate) | FEC committee-total coordinated expenditures (through) | Gap |
|---|---|---|---|
| NRCC | $130,255,059 | $130,255,073 (2026-11-23) | -0.0% |
| NRSC | $100,766,103 | $100,766,118 (2026-11-23) | -0.0% |
| DCCC | $96,247,288 | $96,247,302 (2026-11-23) | -0.0% |
| DSCC | $67,653,728 | $67,653,739 (2026-11-23) | -0.0% |

### Per-race gaps over 2% (regular-report rows vs FEC by_candidate)

| Committee | Race | Regular-report rows here | FEC by_candidate |
|---|---|---|---|
| HMP | AK-AL | $1,612,217 | $607,154 |
| HMP | AZ-01 | $2,378,089 | $794,162 |
| HMP | AZ-02 | $475,200 | $0 |
| HMP | AZ-06 | $2,697,927 | $1,974,609 |
| HMP | CA-13 | $539,483 | $0 |
| HMP | CA-22 | $4,338,214 | $2,456,775 |
| HMP | CA-48 | $4,179,730 | $2,736,000 |
| HMP | CO-05 | $375,842 | $232,472 |
| HMP | CO-08 | $4,196,370 | $2,276,246 |
| HMP | FL-13 | $1,568,259 | $133,832 |
| HMP | FL-14 | $3,268,200 | $608,160 |
| HMP | FL-22 | $4,832,694 | $54,931 |
| HMP | FL-25 | $6,804,160 | $879,053 |
| HMP | IA-01 | $147,603 | $96,657 |
| HMP | IA-02 | $2,392,874 | $1,471,746 |
| HMP | IA-03 | $1,327,907 | $753,924 |
| HMP | KY-06 | $343,060 | $0 |
| HMP | ME-02 | $5,000,081 | $2,114,989 |
| HMP | MI-04 | $2,842,202 | $1,764,059 |
| HMP | MI-07 | $4,526,426 | $2,186,932 |
| HMP | MI-10 | $3,762,832 | $350,776 |
| HMP | MT-01 | $633,963 | $0 |
| HMP | NC-01 | $5,629,151 | $2,862,865 |
| HMP | NC-11 | $2,474,847 | $1,399,255 |
| HMP | NE-02 | $1,477,243 | $1,367,378 |
| HMP | NJ-07 | $1,828,250 | $0 |
| HMP | NM-02 | $250,000 | $204,000 |
| HMP | NY-04 | $268,192 | $0 |
| HMP | NY-17 | $1,011,613 | $473,783 |
| HMP | OH-01 | $785,413 | $0 |
| HMP | OH-07 | $3,298,220 | $0 |
| HMP | OH-09 | $3,057,498 | $1,916,560 |
| HMP | OH-10 | $1,716,374 | $0 |
| HMP | OH-15 | $782,476 | $173,470 |
| HMP | PA-01 | $2,794,605 | $422,451 |
| HMP | PA-07 | $3,482,979 | $586,541 |
| HMP | PA-08 | $2,576,604 | $1,231,378 |
| HMP | PA-10 | $2,111,443 | $765,555 |
| HMP | TX-15 | $3,123,128 | $1,860,298 |
| HMP | TX-28 | $3,059,193 | $645,473 |
| HMP | TX-34 | $4,628,468 | $2,892,888 |
| HMP | TX-35 | $1,333,955 | $39,392 |
| HMP | VA-01 | $3,218,108 | $1,743,334 |
| HMP | VA-02 | $1,847,166 | $1,307,847 |
| HMP | WA-03 | $3,087,571 | $472,336 |
| HMP | WI-01 | $1,337,740 | $0 |
| HMP | WI-03 | $4,097,719 | $1,847,153 |
| CLF | AK-AL | $200,000 | $0 |
| SLF | NH-SEN | $6,298,488 | $6,070,538 |
| MAGA Inc. | VA-05 | $110,478 | $0 |
| No Going Back PAC | VA-05 | $452,499 | $211,386 |

## Rows moved to a different race

These rows were filed under a state or district that disagrees with the candidate's other filings, so they were moved to the candidate's race.

| Committee | Candidate | Reported as | Moved to | Rows | Amount |
|---|---|---|---|---|---|
| ACTIVATE AMERICA | CALVERT, KEN | CA-41 | CA-40 | 9 | $3,516 |
| ACTIVATE AMERICA | KIM, YOUNG | CA-39 | CA-40 | 1 | $1,732 |
| ACTIVATE AMERICA | VALADAO, DAVID | CA-21 | CA-22 | 6 | $2,987 |
| BLACK VOTERS MATTER ACTION PAC | COLOM, SCOTT | FL-SEN | MS-SEN | 1 | $11,000 |
| BUILDING A STRONG AMERICA | ECHOLS, MICHAEL CHARLES | LA-06 | LA-05 | 1 | $85,000 |
| CENTER FORWARD COMMITTEE | JAMES, LINDSAY | IA-08 | IA-02 | 1 | $200,000 |
| CITIZENS FOR A MORE AFFORDABLE FLORIDA | MOSKOWITZ, JARED | FL-23 | FL-25 | 2 | $67,658 |
| CLEAN WAVE | EL-SAYED, ABDUL | MN-SEN | MI-SEN | 1 | $2,150 |
| CLUB FOR GROWTH PAC | MIGUEZ, BLAKE | LA-05 | LA-06 | 2 | $4,017 |
| DCCC | MOSKOWITZ, JARED | FL-23 | FL-25 | 7 | $2,819,556 |
| FREEDOM CAUCUS FUND | BOEBERT, LAUREN | CO-03 | CO-04 | 13 | $389,491 |
| FREEDOM CAUCUS FUND | LAUBACHER, EILEEN | CO-03 | CO-04 | 2 | $154,028 |
| FREEDOM PA | HARVIE, ROBERT J | PA-06 | PA-01 | 1 | $1,500 |
| GROWING ECONOMIC OPPORTUNITIES | BENNETT, REBECCA | NE-07 | NJ-07 | 1 | $100 |
| INDIGO PAC | GRAY, ADAM | OH-09 | CA-13 | 1 | $95 |
| JOBS & PROSPERITY PAC | POINDEXTER, BRIAN | OH-AL | OH-07 | 1 | $25,000 |
| LATINOS FOR CONSERVATIVE VALUES | CAMMACK, KAT | FL-13 | FL-03 | 2 | $30,870 |
| LATINOS FOR CONSERVATIVE VALUES | PAULINA LUNA, ANNA | FL-03 | FL-13 | 1 | $3,000 |
| LGBTQ CONNECTION PAC | HARDING, BRINKER | NE-06 | NE-02 | 37 | $56,756 |
| MAHA PAC | KILEY, KEVIN REP. | CA-03 | CA-06 | 5 | $39,864 |
| MAKE THE ROAD ACTION POLITICAL COMMITTEE | COGNETTI, PAIGE | PA-01 | PA-08 | 1 | $4,410 |
| NATIONAL ASSOCIATION OF REALTORS POLITICAL ACTION COMMITTEE | KILEY, KEVIN REP. | CA-03 | CA-06 | 3 | $68,057 |
| NEBRASKA APPLESEED ACTION FUND | OSBORN, DAN | NB-SEN | NE-SEN | 2 | $31,680 |
| NEBRASKA APPLESEED ACTION FUND | POWELL, DENISE | NB-02 | NE-02 | 4 | $66,680 |
| NRCC | "HURD", "JEFFREY" | CO-08 | CO-03 | 1 | $300,000 |
| OHIO CITIZEN ACTION | LANDSMAN, GREG | OH-15 | OH-01 | 1 | $4,692 |
| OUR HERITAGE MATTERS | GROO, TRAVIS | NC-01 | NC-11 | 1 | $641 |
| PROGRESSIVE TURNOUT PROJECT | MOSKOWITZ, JARED | FL-23 | FL-25 | 6 | $461,116 |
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
| WHEEL DOG PAC | HILL, BILL | AZ-AL | AK-AL | 1 | $417,562 |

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
| CLF | 2026-10-06 | 2026-10-15 | 271 | $67,634,479 |
| NRCC | 2026-11-05 | n/a | 1,106 | $130,255,059 |
| SLF | 2026-09-30 | 2026-10-15 | 274 | $166,415,305 |
| Texas PAC | 2026-10-01 | 2026-10-15 | 35 | $131,529,652 |
| Cornhusker Majority | 2026-09-30 | 2026-12-16 | 15 | $4,745,563 |
| The Maine Standard | 2026-09-30 | 2026-10-15 | 5 | $3,748,587 |
| NRSC | 2026-11-02 | n/a | 138 | $100,766,103 |
| MAGA Inc. | 2026-10-12 | 2026-10-20 | 73 | $33,755,900 |
| No Going Back PAC | 2026-10-19 | 2026-10-20 | 1,157 | $187,807,636 |
| Safety & Affordability PAC | 2026-10-15 | 2026-10-20 | 30 | $16,216,833 |
| Other R | 2026-12-08 | 2026-12-22 | 9,370 | $602,836,675 |
| HMP | 2026-10-15 | 2026-12-22 | 609 | $117,517,039 |
| DCCC | 2026-11-12 | n/a | 646 | $96,247,288 |
| SMP | no general-election spending | n/a | 0 | $0 |
| WinSenate | 2026-09-30 | 2026-10-20 | 173 | $103,737,394 |
| Texas Forever | 2026-09-29 | 2026-10-15 | 2 | $2,113,210 |
| North Star | 2026-09-30 | 2026-10-15 | 23 | $6,300,418 |
| The Georgia Way | 2026-09-29 | 2026-10-15 | 7 | $6,058,657 |
| DSCC | 2026-11-23 | n/a | 358 | $67,653,728 |
| Other D | 2026-12-07 | 2026-12-23 | 21,638 | $800,761,711 |
