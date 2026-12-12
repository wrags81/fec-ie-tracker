# Cleaning log

Data pulled 2026-12-12T00:53:01.

## Rows pulled

- Processed Schedule E rows, House and Senate candidates, 2026 cycle: 83,836 from 1,062 committees
- Raw e-file feed rows from filings received in the last 7 days: 1,893 distinct transactions (3,444 rows returned across overlapping pages)

## Rows added and dropped at each step

Independent expenditures only. "All other committees" is every committee not named in committees.json.

| Step | Committee | Rows | Amount |
|---|---|---|---|
| 1a. E-file rows added (filings not yet in processed data) | All other committees | 1,121 | $15,426,550 |
| 1a. E-file rows added (filings not yet in processed data) | **All** | **1,121** | **$15,426,550** |
| 1b. E-file-only rows ignored (filing already superseded by an amendment) | DCCC | 645 | $70,953,981 |
| 1b. E-file-only rows ignored (filing already superseded by an amendment) | All other committees | 74 | $4,314,228 |
| 1b. E-file-only rows ignored (filing already superseded by an amendment) | **All** | **719** | **$75,268,209** |
| 1c. Processed rows dropped (filing amended by a newer e-file-only filing) | All other committees | 155 | $1,356,363 |
| 1c. Processed rows dropped (filing amended by a newer e-file-only filing) | **All** | **155** | **$1,356,363** |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | All other committees | 4,376 | $219,251,094 |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | CLF | 82 | $38,952,238 |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | HMP | 304 | $35,042,403 |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | No Going Back PAC | 57 | $20,393,712 |
| 2. Dropped: superseded amendment (not the most recent version of the filing) | **All** | **4,819** | **$313,639,446** |
| 3. Dropped: memo / memoed-subtotal rows | All other committees | 3,963 | $8,032,120,897 |
| 3. Dropped: memo / memoed-subtotal rows | HMP | 18 | $1,103,316 |
| 3. Dropped: memo / memoed-subtotal rows | North Star | 1 | $50,000 |
| 3. Dropped: memo / memoed-subtotal rows | WinSenate | 1 | $50,000 |
| 3. Dropped: memo / memoed-subtotal rows | SLF | 2 | $2,060 |
| 3. Dropped: memo / memoed-subtotal rows | **All** | **3,985** | **$8,033,326,273** |
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | All other committees | 20,633 | $1,278,697,680 |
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
| 4a. Dropped: 24/48-hour notice dated within a period covered by a regular report | **All** | **26,492** | **$3,049,982,222** |
| 5. Dropped: not 2026 general (convention) | All other committees | 8 | $1,227 |
| 5. Dropped: not 2026 general (convention) | **All** | **8** | **$1,227** |
| 5. Dropped: not 2026 general (general in another year) | All other committees | 483 | $1,001,330,227 |
| 5. Dropped: not 2026 general (general in another year) | HMP | 3 | $30,906 |
| 5. Dropped: not 2026 general (general in another year) | **All** | **486** | **$1,001,361,133** |
| 5. Dropped: not 2026 general (no or other code) | All other committees | 1 | $5,027 |
| 5. Dropped: not 2026 general (no or other code) | **All** | **1** | **$5,027** |
| 5. Dropped: not 2026 general (other) | All other committees | 23 | $1,001,114,619 |
| 5. Dropped: not 2026 general (other) | **All** | **23** | **$1,001,114,619** |
| 5. Dropped: not 2026 general (primary) | All other committees | 13,119 | $1,708,258,575 |
| 5. Dropped: not 2026 general (primary) | SLF | 83 | $6,844,268 |
| 5. Dropped: not 2026 general (primary) | North Star | 2 | $1,010,128 |
| 5. Dropped: not 2026 general (primary) | WinSenate | 4 | $617,896 |
| 5. Dropped: not 2026 general (primary) | CLF | 21 | $264,240 |
| 5. Dropped: not 2026 general (primary) | **All** | **13,229** | **$1,716,995,107** |
| 5. Dropped: not 2026 general (runoff) | All other committees | 769 | $64,487,434 |
| 5. Dropped: not 2026 general (runoff) | MAGA Inc. | 2 | $827,711 |
| 5. Dropped: not 2026 general (runoff) | CLF | 4 | $400,000 |
| 5. Dropped: not 2026 general (runoff) | **All** | **775** | **$65,715,145** |
| 5. Dropped: not 2026 general (special) | All other committees | 713 | $27,512,208 |
| 5. Dropped: not 2026 general (special) | MAGA Inc. | 33 | $1,708,262 |
| 5. Dropped: not 2026 general (special) | HMP | 6 | $930,876 |
| 5. Dropped: not 2026 general (special) | **All** | **752** | **$30,151,346** |

Final cleaned general-election independent expenditure rows: **33,643**, $2,143,811,416.

Coordinated party expenditure rows added (Schedule F): **2,248**, $394,922,179.
- NRCC filing 2039287: 213 Schedule F rows read from the raw filing because the API had not loaded them
- NRCC filing 2033415: 339 Schedule F rows read from the raw filing because the API had not loaded them
- NRCC filing 2058177: 487 Schedule F rows read from the raw filing because the API had not loaded them
- NRSC filing 2032982: 35 Schedule F rows read from the raw filing because the API had not loaded them
- NRSC filing 2057124: 25 Schedule F rows read from the raw filing because the API had not loaded them
- NRSC filing 2038496: 11 Schedule F rows read from the raw filing because the API had not loaded them
- DCCC filing 2058432: 303 Schedule F rows read from the raw filing because the API had not loaded them
- DCCC filing 2059875: 111 Schedule F rows read from the raw filing because the API had not loaded them
- DCCC filing 2033299: 139 Schedule F rows read from the raw filing because the API had not loaded them
- DSCC filing 2038862: 61 Schedule F rows read from the raw filing because the API had not loaded them
- DSCC filing 2057577: 100 Schedule F rows read from the raw filing because the API had not loaded them
- DSCC filing 2033001: 164 Schedule F rows read from the raw filing because the API had not loaded them

Notice cut-off for the named committees (latest regular-report coverage end date): CLF 2026-11-23; SLF 2026-11-23; Texas PAC 2026-11-23; Cornhusker Majority 2026-11-23; The Maine Standard 2026-11-23; MAGA Inc. 2026-11-23; No Going Back PAC 2026-11-23; Safety & Affordability PAC 2026-11-23; HMP 2026-11-23; SMP 2026-11-23; WinSenate 2026-11-23; Texas Forever 2026-11-23; North Star 2026-11-23; The Georgia Way 2026-11-23. For all other committees the cut-off is the latest date among that committee's regular-report rows.

## Expenditures by other committees that could not be assigned to a party side

582 rows, $1,010,260,241. These are left out of the tables and charts.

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

Plus 64 smaller groups totalling $1,256,356.

5 rows ($946,106) are dated after the current week; they are in the transaction file but not the weekly tables or charts.

## Reconciliation against FEC aggregates

The FEC's `/schedules/schedule_e/by_candidate/` aggregates and committee totals are built from regular reports only, so they stop at each committee's latest regular-report coverage end date and exclude 24/48-hour notices. The comparison below therefore uses the regular-report rows in this dataset, across all election types, for the named committees. Spending after the coverage end date, and spending by the other committees, has no FEC aggregate checked here.

| Committee | Regular-report rows here | FEC by_candidate total | Gap | FEC committee-total IEs (through) | Gap |
|---|---|---|---|---|---|
| CLF | $67,898,719 | $67,698,719 | +0.3% | $223,013,725 (2026-11-23) | -69.6% **(over 2%)** |
| NRCC | $0 | $0 | n/a | $0 (2026-11-23) | n/a |
| SLF | $173,259,573 | $172,580,172 | +0.4% | $352,658,785 (2026-11-23) | -50.9% **(over 2%)** |
| Texas PAC | $131,529,652 | $131,529,652 | +0.0% | $181,850,225 (2026-11-23) | -27.7% **(over 2%)** |
| Cornhusker Majority | $4,745,568 | $4,745,568 | +0.0% | $7,079,253 (2026-11-23) | -33.0% **(over 2%)** |
| The Maine Standard | $3,748,587 | $3,748,587 | +0.0% | $9,914,100 (2026-11-23) | -62.2% **(over 2%)** |
| NRSC | $0 | $0 | n/a | $0 (2026-11-23) | n/a |
| MAGA Inc. | $2,535,973 | $2,535,973 | +0.0% | $44,096,873 (2026-11-23) | -94.2% **(over 2%)** |
| No Going Back PAC | $187,807,636 | $187,566,523 | +0.1% | $273,507,360 (2026-11-23) | -31.3% **(over 2%)** |
| Safety & Affordability PAC | $16,216,833 | $16,216,833 | +0.0% | $63,209,520 (2026-11-23) | -74.3% **(over 2%)** |
| HMP | $45,720,411 | $44,661,964 | +2.3% **(over 2%)** | $281,932,507 (2026-11-23) | -83.8% **(over 2%)** |
| DCCC | $0 | $0 | n/a | $0 (2026-11-23) | n/a |
| SMP | $0 | $0 | n/a | $0 (2026-11-23) | n/a |
| WinSenate | $104,355,290 | $104,355,290 | +0.0% | $282,293,607 (2026-11-23) | -63.0% **(over 2%)** |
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
| HMP | NJ-07 | $1,058,447 | $0 |
| CLF | AK-AL | $200,000 | $0 |
| SLF | NH-SEN | $6,298,488 | $6,070,538 |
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
| FREEDOM CAUCUS FUND | BOEBERT, LAUREN | CO-03 | CO-04 | 13 | $389,489 |
| FREEDOM CAUCUS FUND | LAUBACHER, EILEEN | CO-03 | CO-04 | 2 | $154,028 |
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
| TOGETHER WE ELECT PAC | CASTOR, KATHY | AZ-01 | FL-14 | 1 | $14 |
| TOGETHER WE ELECT PAC | JACKSON, TROY DALE | MP-SEN | ME-SEN | 1 | $10 |
| VOTERS OF TOMORROW PAC | PERRIELLO, THOMAS STUART PRICE | CA-22 | VA-05 | 1 | $128 |
| VOTERS OF TOMORROW PAC | PERRIELLO, THOMAS STUART PRICE | MT-01 | VA-05 | 1 | $857 |
| VOTERS OF TOMORROW PAC | VILLEGAS, RANDY | CA-48 | CA-22 | 1 | $138 |
| WHEEL DOG PAC | HILL, BILL | AZ-AL | AK-AL | 1 | $417,562 |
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
| CLF | 2026-10-06 | 2026-10-15 | 271 | $67,634,479 |
| NRCC | 2026-11-05 | n/a | 1,106 | $130,255,059 |
| SLF | 2026-09-30 | 2026-10-15 | 274 | $166,415,305 |
| Texas PAC | 2026-10-01 | 2026-10-15 | 35 | $131,529,652 |
| Cornhusker Majority | 2026-10-05 | 2026-10-15 | 15 | $4,745,568 |
| The Maine Standard | 2026-09-30 | 2026-10-15 | 5 | $3,748,587 |
| NRSC | 2026-11-02 | n/a | 138 | $100,766,103 |
| MAGA Inc. | no general-election spending | n/a | 0 | $0 |
| No Going Back PAC | 2026-10-19 | 2026-10-20 | 1,157 | $187,807,636 |
| Safety & Affordability PAC | 2026-10-15 | 2026-10-20 | 30 | $16,216,833 |
| Other R | 2026-12-11 | 2026-12-11 | 9,416 | $602,792,711 |
| HMP | 2026-09-30 | 2026-10-20 | 406 | $44,758,628 |
| DCCC | 2026-11-12 | n/a | 646 | $96,247,288 |
| SMP | no general-election spending | n/a | 0 | $0 |
| WinSenate | 2026-09-30 | 2026-10-20 | 173 | $103,737,394 |
| Texas Forever | 2026-09-29 | 2026-10-15 | 2 | $2,113,210 |
| North Star | 2026-09-30 | 2026-10-15 | 23 | $6,300,418 |
| The Georgia Way | 2026-09-29 | 2026-10-15 | 7 | $6,058,657 |
| DSCC | 2026-11-23 | n/a | 358 | $67,653,728 |
| Other D | 2026-12-10 | 2026-12-11 | 21,824 | $799,006,230 |
