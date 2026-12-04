# Data Audit (Pre-Cleaning)

Generated on: 2026-12-04 14:14:24 PST

This report is **read-only**. No rows or columns were altered or removed.

## Table 1: `season_table.csv` (Descriptive — Pitcher x Pitch Type x Season)

- Rows: **3772** | Columns: **24**
- Identifier columns checked for uniqueness: `season`, `player_id`, `pitch_type`

### Column Profile

| column | class | missing_pct | distinct | summary |
|---|---|---|---|---|
| player_id | integer | 0 | 801 | min=434378, med=669060, mean=657768.84, max=837227 |
| pitch_type | character | 0 | 7 | FF (992); SI (620); SL (591) |
| last_name, first_name | character | 0 | 801 | Buehler, Walker (14); Lorenzen, Michael (14); Rea, Colin (14) |
| team_name_alt | character | 0 | 30 | KC (152); MIA (143); CHC (142) |
| pitch_name | character | 0 | 7 | 4-Seam Fastball (992); Sinker (620); Slider (591) |
| run_value_per_100 | numeric | 0 | 107 | min=-7.4, med=0.1, mean=-0.02, max=4.9 |
| run_value | integer | 0 | 46 | min=-21, med=0, mean=0.54, max=30 |
| pitches | integer | 0 | 796 | min=100, med=254, mean=328.31, max=1677 |
| pitch_usage | numeric | 0 | 614 | min=3.5, med=24.3, mean=27.27, max=86.2 |
| pa | integer | 0 | 310 | min=10, med=65, mean=84.19, max=437 |
| ba | numeric | 0 | 372 | min=0, med=0.24, mean=0.25, max=0.58 |
| slg | numeric | 0 | 613 | min=0, med=0.4, mean=0.41, max=1.22 |
| woba | numeric | 0 | 443 | min=0.05, med=0.32, mean=0.33, max=0.7 |
| whiff_percent | numeric | 0 | 468 | min=0, med=24.2, mean=25.12, max=62.5 |
| k_percent | numeric | 0 | 482 | min=0, med=20.9, mean=21.79, max=67.9 |
| put_away | numeric | 0 | 327 | min=0, med=18.4, mean=18.35, max=50 |
| est_ba | numeric | 0 | 322 | min=0.05, med=0.24, mean=0.24, max=0.47 |
| est_slg | numeric | 0 | 577 | min=0.05, med=0.4, mean=0.4, max=0.96 |
| est_woba | numeric | 0 | 379 | min=0.07, med=0.32, mean=0.32, max=0.57 |
| hard_hit_percent | numeric | 0 | 463 | min=0, med=39.3, mean=38.84, max=83.3 |
| avg_speed | numeric | 0 | 277 | min=52.8, med=89.5, mean=89.1, max=101.4 |
| avg_spin | integer | 0 | 1213 | min=843, med=2318, mean=2306.41, max=3368 |
| hand | character | 0 | 2 | R (2677); L (1095) |
| season | integer | 0 | 2 | min=2025, med=2026, mean=2025.51, max=2026 |

### Potential Issues Found

#### 1. Duplicated Identifiers (`season + player_id + pitch_type`)
- Flagged rows: **0**

#### Implausible Velocity (`avg_speed` outside 60 to 110 mph)
- Flagged rows: **1**
| season | player_id | pitch_type | last_name, first_name | avg_speed |
|---|---|---|---|---|
| 2025 | 571771 | CU | Hernández, Enrique | 52.8 |

#### Implausible Spin Rate (`avg_spin` outside 300 to 4,000 rpm)
- Flagged rows: **0**

#### Out-of-Range Whiff % (`whiff_percent` outside 0 to 100)
- Flagged rows: **0**

#### Pitch Types Outside Planned Seven (`FF, SI, FC, SL, CU, CH, ST`)
- Flagged rows: **0**

## Table 2: `prediction_table.csv` (Predictive — 2025 Predictors -> 2026 Outcome)

- Rows: **1199** | Columns: **25**
- Identifier columns checked for uniqueness: `player_id`, `pitch_type`

### Column Profile

| column | class | missing_pct | distinct | summary |
|---|---|---|---|---|
| player_id | integer | 0 | 426 | min=445276, med=666200, mean=653752.83, max=820862 |
| pitch_type | character | 0 | 7 | FF (323); SI (204); SL (188) |
| last_name, first_name_2025 | character | 0 | 426 | Buehler, Walker (7); Lorenzen, Michael (7); Rea, Colin (7) |
| team_name_alt_2025 | character | 0 | 30 | KC (59); MIA (56); TEX (53) |
| pitch_name_2025 | character | 0 | 7 | 4-Seam Fastball (323); Sinker (204); Slider (188) |
| run_value_per_100_2025 | numeric | 0 | 87 | min=-5.7, med=0.3, mean=0.22, max=4.9 |
| run_value_2025 | integer | 0 | 42 | min=-21, med=1, mean=1.18, max=25 |
| pitches_2025 | integer | 0 | 586 | min=100, med=312, mean=386.98, max=1651 |
| pitch_usage_2025 | numeric | 0 | 485 | min=3.5, med=25.4, mean=28.6, max=85.6 |
| pa_2025 | integer | 0 | 258 | min=13, med=79, mean=99.44, max=437 |
| ba_2025 | numeric | 0 | 283 | min=0.05, med=0.24, mean=0.24, max=0.5 |
| slg_2025 | numeric | 0 | 428 | min=0.05, med=0.39, mean=0.39, max=0.89 |
| woba_2025 | numeric | 0 | 329 | min=0.08, med=0.32, mean=0.31, max=0.59 |
| whiff_percent_2025 | numeric | 0 | 390 | min=4.3, med=24.9, mean=25.85, max=62.5 |
| k_percent_2025 | numeric | 0 | 410 | min=0, med=21.9, mean=22.89, max=67.9 |
| put_away_2025 | numeric | 0 | 270 | min=0, med=18.8, mean=18.94, max=50 |
| est_ba_2025 | numeric | 0 | 252 | min=0.06, med=0.24, mean=0.24, max=0.45 |
| est_slg_2025 | numeric | 0 | 420 | min=0.1, med=0.39, mean=0.4, max=0.86 |
| est_woba_2025 | numeric | 0 | 293 | min=0.07, med=0.31, mean=0.31, max=0.55 |
| hard_hit_percent_2025 | numeric | 0 | 373 | min=0, med=40, mean=39.68, max=71.4 |
| avg_speed_2025 | numeric | 0 | 240 | min=71.3, med=89.6, mean=89.21, max=101.2 |
| avg_spin_2025 | integer | 0 | 707 | min=936, med=2320, mean=2315.15, max=3248 |
| hand_2025 | character | 0 | 2 | R (848); L (351) |
| whiff_percent_2026 | numeric | 0 | 380 | min=1.7, med=23.9, mean=24.99, max=56.3 |
| pitches_2026 | integer | 0 | 586 | min=100, med=309, mean=378.76, max=1677 |

### Potential Issues Found

#### 1. Duplicated Identifiers (`player_id + pitch_type`)
- Flagged rows: **0**

#### Implausible Velocity (`avg_speed_2025` outside 60 to 110 mph)
- Flagged rows: **0**

#### Implausible Spin Rate (`avg_spin_2025` outside 300 to 4,000 rpm)
- Flagged rows: **0**

#### Out-of-Range Whiff % (`whiff_percent_2026` outside 0 to 100)
- Flagged rows: **0**

#### Pitch Types Outside Planned Seven (`FF, SI, FC, SL, CU, CH, ST`)
- Flagged rows: **0**

