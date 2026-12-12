# Momentum ranking (data up to 2026-12-11)

Ranked **21** of 28 symbols. Score is 0-100 (percentile-based, relative to this list only).

- WARNING: corporate actions could not be checked for: MINOLTAF. A rights issue, demerger or bonus that is not in corporate_actions.csv would make their returns wrong.

| rank | symbol | score | ret_3m_% | ret_6m_% | ret_1y_% | ret_12m_ex1m_% | volatility_% | below_52w_high_% | close | flag |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | GUJINJEC | 91.4 | 33.9 | 16.3 | 349.0 | 256.8 | 52.7 | 1.8 | 13.5 |  |
| 2 | ROLEXRINGS | 90.2 | 16.4 | 41.4 | 49.6 | 60.0 | 50.4 | 8.6 | 199.39 |  |
| 3 | AEGISVOPAK | 80.7 | 5.8 | 31.8 | 25.0 | 14.5 | 47.1 | 1.9 | 312.2 |  |
| 4 | SBIN | 77.4 | 14.6 | 12.4 | 18.5 | 12.1 | 21.0 | 7.1 | 1141.0 |  |
| 5 | PAYTM | 74.8 | -5.7 | 53.8 | 30.7 | 48.7 | 41.9 | 12.1 | 1705.0 |  |
| 6 | MWL | 70.5 | 0.9 | 9.2 | 51.8 | 46.9 | 37.0 | 8.2 | 40.96 |  |
| 7 | TRIVENI | 66.9 | 4.5 | 11.0 | 23.6 | 16.6 | 44.2 | 11.1 | 266.81 |  |
| 8 | KFINTECH | 63.3 | 9.7 | 14.5 | -6.2 | -9.6 | 34.9 | 10.4 | 986.9 |  |
| 9 | HDFCBANK | 63.3 | 22.5 | 10.5 | -13.4 | -19.7 | 23.5 | 13.4 | 867.65 |  |
| 10 | HDFCAMC | 61.9 | 11.6 | 0.9 | 0.3 | -0.4 | 29.1 | 6.3 | 2682.5 |  |
| 11 | KAJARIACER | 48.6 | -8.3 | -1.3 | 6.8 | 14.1 | 22.6 | 10.8 | 1124.6 |  |
| 12 | INFY | 43.3 | 16.0 | 5.3 | -24.7 | -28.6 | 34.1 | 28.7 | 1204.0 |  |
| 13 | BRIGADE | 42.1 | -7.1 | 9.8 | -10.7 | -17.4 | 41.5 | 16.7 | 593.25 |  |
| 14 | MINOLTAF | 38.6 | -1.4 | -11.1 | 7.1 | -3.9 | 43.6 | 20.9 | 1.36 | unverified |
| 15 | PFOCUS | 37.6 | -21.9 | 3.7 | 20.9 | 34.4 | 55.3 | 32.1 | 242.79 |  |
| 16 | GUJTHEM | 35.5 | -17.2 | -7.5 | -10.2 | -0.3 | 43.5 | 22.8 | 350.1 |  |
| 17 | GOLDIAM | 31.9 | -14.2 | -23.5 | 0.1 | 12.5 | 44.6 | 27.4 | 278.8 |  |
| 18 | VBL | 28.8 | 0.4 | -22.7 | -12.9 | -9.8 | 29.6 | 23.2 | 418.0 |  |
| 19 | ZFCVINDIA | 24.0 | -18.9 | -16.7 | -12.2 | -0.9 | 30.0 | 23.0 | 2067.6 |  |
| 20 | JIOFIN | 21.9 | -7.3 | -11.9 | -29.1 | -24.4 | 25.3 | 29.8 | 213.1 |  |
| 21 | TEAMLEASE | 7.1 | -17.5 | -27.4 | -36.1 | -37.4 | 28.3 | 36.3 | 1023.9 |  |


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
| JBCHEPHARM | 2025-07-31 | 2026-07-16 | 236 | 36.1 | stopped trading or very thin (last trade 2026-07-16) |
| GUJENERGY | 2026-07-01 | 2026-12-11 | 114 | -21.4 | listed less than a year ago |


*Research shortlist only, not investment advice. Returns look back 90 / 180 / 365 calendar days from today, like Screener, so small differences remain if another site used a different day. ret_12m_ex1m skips the latest month.*
