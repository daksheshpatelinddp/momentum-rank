# Momentum ranking (data up to 2026-12-18)

Ranked **21** of 28 symbols. Score is 0-100 (percentile-based, relative to this list only).

- WARNING: corporate actions could not be checked for: MINOLTAF. A rights issue, demerger or bonus that is not in corporate_actions.csv would make their returns wrong.

| rank | symbol | score | ret_3m_% | ret_6m_% | ret_1y_% | ret_12m_ex1m_% | volatility_% | below_52w_high_% | close | flag |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | GUJINJEC | 92.9 | 42.3 | 17.2 | 327.2 | 216.6 | 54.7 | 0.0 | 14.09 |  |
| 2 | ROLEXRINGS | 92.1 | 18.6 | 40.4 | 60.4 | 57.5 | 50.3 | 6.5 | 204.11 |  |
| 3 | SBIN | 77.1 | 11.6 | 6.8 | 13.4 | 17.9 | 22.0 | 9.4 | 1112.0 |  |
| 4 | AEGISVOPAK | 76.0 | -0.8 | 26.8 | 19.6 | 9.0 | 46.8 | 1.9 | 312.35 |  |
| 5 | PAYTM | 67.9 | -9.2 | 54.2 | 25.7 | 29.2 | 41.8 | 13.4 | 1680.0 |  |
| 6 | HDFCBANK | 65.7 | 19.9 | 11.5 | -11.1 | -16.6 | 23.1 | 12.5 | 876.45 |  |
| 7 | KFINTECH | 65.5 | 9.1 | 12.2 | -5.9 | -13.2 | 34.8 | 7.9 | 1015.0 |  |
| 8 | MWL | 63.8 | -6.7 | 5.4 | 45.1 | 55.4 | 37.0 | 11.1 | 39.67 |  |
| 9 | HDFCAMC | 62.9 | 11.3 | 0.4 | 1.0 | 0.6 | 29.2 | 5.7 | 2700.0 |  |
| 10 | TRIVENI | 60.0 | 10.0 | 3.8 | 16.2 | 4.4 | 44.9 | 12.4 | 262.79 |  |
| 11 | KAJARIACER | 54.0 | -6.7 | -3.7 | 6.5 | 14.2 | 22.1 | 11.0 | 1122.3 |  |
| 12 | MINOLTAF | 49.8 | 6.5 | 0.7 | 5.8 | -10.8 | 44.3 | 14.5 | 1.47 | unverified |
| 13 | PFOCUS | 45.2 | -26.9 | 12.1 | 14.5 | 21.6 | 54.5 | 29.6 | 251.64 |  |
| 14 | BRIGADE | 45.0 | -6.8 | 8.2 | -10.9 | -12.9 | 40.3 | 18.7 | 579.35 |  |
| 15 | VBL | 39.5 | 3.3 | -15.0 | -7.1 | -10.4 | 30.1 | 19.9 | 436.0 |  |
| 16 | INFY | 35.5 | 4.5 | 3.1 | -32.9 | -33.4 | 33.1 | 35.0 | 1098.9 |  |
| 17 | GOLDIAM | 35.5 | -9.1 | -15.6 | 7.0 | 5.7 | 45.6 | 22.6 | 297.1 |  |
| 18 | GUJTHEM | 28.3 | -17.6 | -12.5 | -13.1 | -11.3 | 43.2 | 22.3 | 352.05 |  |
| 19 | JIOFIN | 19.0 | -8.6 | -13.7 | -29.2 | -23.6 | 25.2 | 30.8 | 210.12 |  |
| 20 | ZFCVINDIA | 18.3 | -14.4 | -21.4 | -21.3 | -14.7 | 29.4 | 23.9 | 2042.8 |  |
| 21 | TEAMLEASE | 6.0 | -21.3 | -33.8 | -40.2 | -38.1 | 28.5 | 40.3 | 959.0 |  |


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
| JBCHEPHARM | 2025-08-06 | 2026-07-16 | 232 | 45.2 | stopped trading or very thin (last trade 2026-07-16) |
| GUJENERGY | 2026-07-01 | 2026-12-18 | 119 | -24.6 | listed less than a year ago |


*Research shortlist only, not investment advice. Returns look back 90 / 180 / 365 calendar days from today, like Screener, so small differences remain if another site used a different day. ret_12m_ex1m skips the latest month.*
