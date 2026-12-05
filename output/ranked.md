# Momentum ranking (data up to 2026-12-04)

Ranked **21** of 28 symbols. Score is 0-100 (percentile-based, relative to this list only).

- WARNING: corporate actions could not be checked for: MINOLTAF. A rights issue, demerger or bonus that is not in corporate_actions.csv would make their returns wrong.

| rank | symbol | score | ret_3m_% | ret_6m_% | ret_1y_% | ret_12m_ex1m_% | volatility_% | below_52w_high_% | close | flag |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ROLEXRINGS | 81.4 | 8.0 | 34.3 | 69.9 | 88.4 | 49.1 | 15.0 | 185.41 |  |
| 2 | PAYTM | 79.8 | 5.2 | 69.1 | 29.8 | 32.5 | 43.4 | 10.0 | 1745.0 |  |
| 3 | SBIN | 79.5 | 10.9 | 14.8 | 16.0 | 3.6 | 21.1 | 8.2 | 1126.9 |  |
| 4 | MWL | 79.3 | 8.2 | 11.7 | 60.3 | 49.3 | 36.9 | 6.5 | 41.74 |  |
| 5 | AEGISVOPAK | 73.8 | 5.9 | 63.5 | 16.1 | -8.8 | 50.0 | 5.3 | 301.3 |  |
| 6 | GUJINJEC | 71.9 | 7.1 | -0.8 | 295.8 | 261.5 | 51.4 | 12.9 | 11.89 |  |
| 7 | KAJARIACER | 70.0 | -2.6 | 12.3 | 14.5 | 14.3 | 22.3 | 4.3 | 1207.2 |  |
| 8 | HDFCBANK | 68.3 | 21.1 | 16.7 | -14.1 | -24.2 | 23.9 | 14.1 | 862.1 |  |
| 9 | HDFCAMC | 62.9 | 6.3 | 6.5 | 1.3 | 2.4 | 31.2 | 8.8 | 2612.0 |  |
| 10 | TRIVENI | 61.7 | -3.6 | 20.7 | 25.8 | 15.0 | 44.4 | 11.4 | 265.84 |  |
| 11 | KFINTECH | 56.9 | 5.7 | 17.3 | -7.9 | -13.1 | 35.8 | 10.9 | 982.0 |  |
| 12 | BRIGADE | 45.5 | -13.5 | 24.9 | -9.1 | -15.0 | 41.2 | 15.4 | 602.25 |  |
| 13 | VBL | 37.6 | 6.2 | -17.1 | -9.8 | -9.7 | 29.3 | 20.4 | 432.9 |  |
| 14 | PFOCUS | 37.1 | -23.2 | -4.7 | 26.5 | 54.6 | 54.9 | 34.0 | 235.88 |  |
| 15 | MINOLTAF | 36.0 | -9.0 | -19.5 | 16.8 | 10.6 | 44.3 | 23.3 | 1.32 | unverified |
| 16 | GOLDIAM | 35.0 | -18.6 | -8.6 | 0.2 | 14.9 | 49.2 | 26.8 | 281.15 |  |
| 17 | INFY | 31.2 | 3.7 | -1.4 | -27.5 | -27.8 | 33.7 | 30.7 | 1171.3 |  |
| 18 | GUJTHEM | 29.5 | -18.0 | -16.0 | -10.6 | 2.8 | 43.3 | 25.5 | 337.45 |  |
| 19 | ZFCVINDIA | 28.8 | -17.9 | -11.6 | -15.1 | -6.4 | 30.2 | 22.0 | 2094.2 |  |
| 20 | JIOFIN | 24.3 | -9.6 | -5.4 | -28.7 | -24.4 | 26.4 | 28.7 | 216.5 |  |
| 21 | TEAMLEASE | 9.5 | -16.7 | -24.7 | -36.3 | -33.3 | 28.1 | 36.3 | 1041.5 |  |


## Corporate-action sources used in this run

- NSE daily file: NOT used - it reproduced only 0 of 4 known events (its previous close is not adjusted for corporate actions).
  - expected HDFCBANK 2025-08-26 factor 0.5, source showed no change
  - expected BRIGADE 2026-06-17 factor 0.75, source showed no change
  - expected GOLDIAM 2026-07-10 factor 0.75, source showed no change
  - expected TRIVENI 2026-07-22 factor 0.603, source showed no change
- NSE website API: not usable - JSONDecodeError: Expecting value: line 2 column 1 (char 1).
- BSE daily file: NOT used - it reproduced only 0 of 5 known events (its previous close is not adjusted for corporate actions).
  - expected HDFCBANK 2025-08-26 factor 0.5, source showed no change
  - expected BRIGADE 2026-06-17 factor 0.75, source showed no change
  - expected GOLDIAM 2026-07-10 factor 0.75, source showed no change
  - expected TRIVENI 2026-07-22 factor 0.603, source showed no change
  - expected GUJINJEC 2026-07-08 factor 0.1, source showed no change
- Prices for INRADIA, MINOLTAF, GUJINJEC come from BSE.
- NSE announcements: VALIDATED - reproduced 4 of 5 known events, so it is used for every bonus, split, rights issue and demerger.
  - expected GUJINJEC 2026-07-08 factor 0.1, source showed no change
- BSE announcements: not usable - ConnectionError: HTTP 403.
- Yahoo Finance (bonus/split only): checked 0 of 3 stocks; no Yahoo data for GUJINJEC, INRADIA, MINOLTAF.


## Corporate-action adjustments applied

| symbol | ex-date | factor | source | announcement / note |
|---|---|---|---|---|
| HDFCBANK | 2025-08-26 | 0.5 | manual | 1:1 bonus |
| ROLEXRINGS | 2025-10-17 | 0.1 | nse-announcement | Face Value Split (Sub-Division) - From Rs 10/- Per Share To Re 1/- Per |
| HDFCAMC | 2025-11-26 | 0.5 | nse-announcement | Bonus 1:1 |
| BRIGADE | 2026-06-17 | 0.75 | manual | 1:3 bonus |
| ZFCVINDIA | 2026-06-24 | 0.1667 | nse-announcement | Bonus 5:1 |
| GUJINJEC | 2026-07-08 | 0.1 | manual | 10:1 split |
| GOLDIAM | 2026-07-10 | 0.75 | manual | 1:3 bonus |
| MWL | 2026-07-10 | 0.1 | nse-announcement | Face Value Split (Sub-Division) - From Rs 10/- Per Share To Re 1/- Per |
| TRIVENI | 2026-07-22 | 0.603 | manual | spin-off (checked against Screener returns) |


**Not found in NSE or BSE data** (typo, renamed, SME or not listed): MRSS, 539229, KEDIACN, 508993


## Not ranked (not enough usable price history)

| symbol | first trade | last trade | trading days | return over that period % | why not ranked |
|---|---|---|---|---|---|
| INRADIA | 2025-08-06 | 2026-07-20 | 10 | 40.4 | stopped trading or very thin (last trade 2026-07-20) |
| JBCHEPHARM | 2025-07-23 | 2026-07-16 | 242 | 42.6 | stopped trading or very thin (last trade 2026-07-16) |
| GUJENERGY | 2026-07-01 | 2026-12-04 | 109 | -22.2 | listed less than a year ago |


*Research shortlist only, not investment advice. Returns look back 90 / 180 / 365 calendar days from today, like Screener, so small differences remain if another site used a different day. ret_12m_ex1m skips the latest month.*
