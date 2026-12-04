# Data Codebook

Generated on: 
2026-12-04 14:14:34 PST

Replace `UNDOCUMENTED` labels with exact definitions from Baseball Savant's glossary/documentation.

## Cleaned `season_table_clean.csv` (Descriptive)

| Variable | Type | Missing % | Observed Range / Values | Source / Role Notes |
|---|---|---|---|---|
| `player_id` | Integer (UNDOCUMENTED label) | 0% | 434378 to 837227 | MLBAM pitcher identifier (joined key) |
| `pitch_type` | Categorical / Text (UNDOCUMENTED label) | 0% | CH, CU, FF, SL, ST, FC, SI | Pitch arsenal code: FF, SI, FC, SL, CU, CH, ST |
| `player_name` | Categorical / Text (UNDOCUMENTED label) | 0% | 801 distinct values | Renamed from 'last_name, first_name' (UNDOCUMENTED) |
| `team_name_alt` | Categorical / Text (UNDOCUMENTED label) | 0% | 30 distinct values | UNDOCUMENTED |
| `pitch_name` | Categorical / Text (UNDOCUMENTED label) | 0% | Changeup, Curveball, 4-Seam Fastball, Slider, Sweeper, Cutter, Sinker | UNDOCUMENTED |
| `run_value_per_100` | Numeric (UNDOCUMENTED label) | 0% | -7.4 to 4.9 | UNDOCUMENTED |
| `run_value` | Integer (UNDOCUMENTED label) | 0% | -21 to 30 | UNDOCUMENTED |
| `pitches` | Integer (UNDOCUMENTED label) | 0% | 100 to 1677 | UNDOCUMENTED |
| `pitch_usage` | Numeric (UNDOCUMENTED label) | 0% | 3.5 to 86.2 | UNDOCUMENTED |
| `pa` | Integer (UNDOCUMENTED label) | 0% | 10 to 437 | UNDOCUMENTED |
| `ba` | Numeric (UNDOCUMENTED label) | 0% | 0 to 0.583 | UNDOCUMENTED |
| `slg` | Numeric (UNDOCUMENTED label) | 0% | 0 to 1.217 | UNDOCUMENTED |
| `woba` | Numeric (UNDOCUMENTED label) | 0% | 0.048 to 0.698 | UNDOCUMENTED |
| `whiff_percent` | Numeric (UNDOCUMENTED label) | 0% | 0 to 62.5 | UNDOCUMENTED |
| `k_percent` | Numeric (UNDOCUMENTED label) | 0% | 0 to 67.9 | UNDOCUMENTED |
| `put_away` | Numeric (UNDOCUMENTED label) | 0% | 0 to 50 | UNDOCUMENTED |
| `est_ba` | Numeric (UNDOCUMENTED label) | 0% | 0.046 to 0.471 | UNDOCUMENTED |
| `est_slg` | Numeric (UNDOCUMENTED label) | 0% | 0.051 to 0.963 | UNDOCUMENTED |
| `est_woba` | Numeric (UNDOCUMENTED label) | 0% | 0.068 to 0.567 | UNDOCUMENTED |
| `hard_hit_percent` | Numeric (UNDOCUMENTED label) | 0% | 0 to 83.3 | UNDOCUMENTED |
| `avg_speed` | Numeric (UNDOCUMENTED label) | 0% | 52.8 to 101.4 | Joined average pitch velocity from Pitch Arsenals (mph) |
| `avg_spin` | Integer (UNDOCUMENTED label) | 0% | 843 to 3368 | Joined average pitch spin rate from Pitch Arsenals (rpm) |
| `pitcher_hand` | Categorical / Text (UNDOCUMENTED label) | 0% | R, L | Pitcher throwing hand recovered from RHP file (L / R) |
| `season` | Integer (UNDOCUMENTED label) | 0% | 2025 to 2026 | MLB regular season year (2025 or 2026) |
| `vel_band_2mph` | Categorical / Text (UNDOCUMENTED label) | 0% | 17 distinct values | Derived 2-mph velocity bin from avg_speed (Step 4) |
| `high_spin_pitchtype` | Integer (UNDOCUMENTED label) | 0% | 0 to 1 | Derived 0/1 indicator: 1 = above pitch-type median avg_spin, 0 = at/below (Step 4) |

## Cleaned `prediction_table_clean.csv` (Predictive)

| Variable | Type | Missing % | Observed Range / Values | Source / Role Notes |
|---|---|---|---|---|
| `player_id` | Integer (UNDOCUMENTED label) | 0% | 445276 to 820862 | MLBAM pitcher identifier (joined key) |
| `pitch_type` | Categorical / Text (UNDOCUMENTED label) | 0% | FC, CH, CU, FF, SL, SI, ST | Pitch arsenal code: FF, SI, FC, SL, CU, CH, ST |
| `player_name_2025` | Categorical / Text (UNDOCUMENTED label) | 0% | 426 distinct values | 2025 pitcher name (UNDOCUMENTED) |
| `team_name_alt_2025` | Categorical / Text (UNDOCUMENTED label) | 0% | 30 distinct values | UNDOCUMENTED |
| `pitch_name_2025` | Categorical / Text (UNDOCUMENTED label) | 0% | Cutter, Changeup, Curveball, 4-Seam Fastball, Slider, Sinker, Sweeper | UNDOCUMENTED |
| `run_value_per_100_2025` | Numeric (UNDOCUMENTED label) | 0% | -5.7 to 4.9 | UNDOCUMENTED |
| `run_value_2025` | Integer (UNDOCUMENTED label) | 0% | -21 to 25 | UNDOCUMENTED |
| `pitches_2025` | Integer (UNDOCUMENTED label) | 0% | 100 to 1651 | UNDOCUMENTED |
| `pitch_usage_2025` | Numeric (UNDOCUMENTED label) | 0% | 3.5 to 85.6 | UNDOCUMENTED |
| `pa_2025` | Integer (UNDOCUMENTED label) | 0% | 13 to 437 | UNDOCUMENTED |
| `ba_2025` | Numeric (UNDOCUMENTED label) | 0% | 0.049 to 0.5 | UNDOCUMENTED |
| `slg_2025` | Numeric (UNDOCUMENTED label) | 0% | 0.049 to 0.886 | UNDOCUMENTED |
| `woba_2025` | Numeric (UNDOCUMENTED label) | 0% | 0.078 to 0.586 | UNDOCUMENTED |
| `whiff_percent_2025` | Numeric (UNDOCUMENTED label) | 0% | 4.3 to 62.5 | UNDOCUMENTED |
| `k_percent_2025` | Numeric (UNDOCUMENTED label) | 0% | 0 to 67.9 | UNDOCUMENTED |
| `put_away_2025` | Numeric (UNDOCUMENTED label) | 0% | 0 to 50 | UNDOCUMENTED |
| `est_ba_2025` | Numeric (UNDOCUMENTED label) | 0% | 0.055 to 0.446 | UNDOCUMENTED |
| `est_slg_2025` | Numeric (UNDOCUMENTED label) | 0% | 0.099 to 0.862 | UNDOCUMENTED |
| `est_woba_2025` | Numeric (UNDOCUMENTED label) | 0% | 0.068 to 0.547 | UNDOCUMENTED |
| `hard_hit_percent_2025` | Numeric (UNDOCUMENTED label) | 0% | 0 to 71.4 | UNDOCUMENTED |
| `avg_speed_2025` | Numeric (UNDOCUMENTED label) | 0% | 71.3 to 101.2 | 2025 predictor: average pitch velocity (mph) |
| `avg_spin_2025` | Integer (UNDOCUMENTED label) | 0% | 936 to 3248 | 2025 predictor: average pitch spin rate (rpm) |
| `pitcher_hand_2025` | Categorical / Text (UNDOCUMENTED label) | 0% | R, L | 2025 pitcher throwing hand (L / R) |
| `whiff_percent_2026` | Numeric (UNDOCUMENTED label) | 0% | 1.7 to 56.3 | 2026 regression outcome: whiff percentage |
| `pitches_2026` | Integer (UNDOCUMENTED label) | 0% | 100 to 1677 | UNDOCUMENTED |
| `above_median_whiff_2026` | Integer (UNDOCUMENTED label) | 0% | 0 to 1 | 2026 classification target (0/1): 1 = above 2026 pitch-type median whiff_percent_2026 (Step 5) |

