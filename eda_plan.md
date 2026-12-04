# Exploratory Data Analysis Plan (Part 6)

ID | Sub-question | Variables | Summary | Chart | What I expect | What I found
--- | --- | --- | --- | --- | --- | ---
Q1 | Overall whiff rate distribution and count | whiff_percent | n, min, median, mean, max, IQR | Histogram | Wide spread centered around mid-20s | [n=1 rows in q01_whiff.csv; read exact mean/median/r]
Q2 | Distribution of velocity and spin | avg_speed, avg_spin | n, min, median, mean, max, IQR | Histograms | Broad velocity and spin ranges | [n=2 rows in q02_speed_spin.csv; read exact mean/median/r]
Q3 | Whiff rate across seven pitch types | whiff_percent, pitch_type | n, mean, median, IQR | Box plot | Higher whiffs on breaking/offspeed pitches | [n, mean, median, IQR by FF/SI/FC/SL/CU/CH/ST]
Q4 | Velocity vs whiff rate within pitch type | whiff_percent, avg_speed, pitch_type | r and summary by pitch | Scatter + trend | Positive speed link varies by pitch type | [r and within-pitch speed-whiff summary + n]
Q5 | Whiff rate by pitcher throwing hand | whiff_percent, pitcher_hand | n, mean, median by L/R | Grouped plot | Modest difference between L and R | [L vs R n, mean, median whiff rate]
Q6 | High vs low spin within pitch type | whiff_percent, high_spin_pitchtype, pitch_type | n, mean/median gap | Bar plot | Modest spin whiff gap within pitch types | [high-minus-low spin whiff gap + n by pitch]
Q7 | High vs low spin within 2-mph bands | whiff_percent, high_spin_pitchtype, vel_band_2mph, pitch_type | n, under-30 flag, whiff gap | Faceted plot | Uneven gaps; some under-30 row cells | [2-mph band spin gaps, n, and n < 30 flags]
Q8 | Comparison across 2025 and 2026 seasons | whiff_percent, avg_speed, avg_spin, season | n, mean/median by season | Comparison plot | Similar distributions across seasons | [2025 vs 2026 n, mean, median whiff/speed/spin]
Q9 | Missing values and under-30 row cells | Key columns, vel_band_2mph | Missing count, under-30 count | Summary table | Minimal missingness; some under-30 cells | [missing counts per column & count of n < 30 cells]
Q10 | Correlations with whiff and binary target | Numeric + above_median_whiff_2026 | Matrix + abs(r) >= 0.20 | Heat map | At least one abs(r) >= 0.20 on numeric target | [n=21 rows in q10_corr.csv; read exact mean/median/r]
