# Interactive Visualization Plan (Part 7 / Part 11)

| View | Sub-question | HTML mode | Reader action & screen update | Data needed |
|---|---|---|---|---|
| Fig 1: Whiff distribution | Q1 | Static | Displays overall whiff rate histogram and median reference line | Summary histogram bins + median from season_table_clean |
| Fig 2: Whiff by pitch type | Q3 | Interactive | Toggle pitch types on/off to compare whiff distributions across arsenal | Pitch-type summary stats from season_table_clean |
| Fig 3: Velocity vs whiff | Q4 | Interactive | Hover points/lines to inspect pitch type, velocity (mph), and whiff rate (%) | Velocity, whiff rate, and pitch type rows (< 5,000 points) |
| Fig 4: Spin whiff gap | Q6 | Static | Displays high-minus-low spin mean whiff gap (pp) per pitch type | Mean whiff gap table by pitch type |
| Fig 5: 2025 speed vs 2026 whiff | Q10 | Interactive | Filter or highlight LHP vs RHP to inspect 2025 velocity vs 2026 whiff rate | Matched prediction rows (< 5,000 points) |
| Fig 6: Correlation heat map | Q10 | Static | Displays correlation matrix values with zero-centered diverging colors | Rounded correlation matrix |
| Explorer: Coach filter view | Q6 / Q7 | Interactive | Controls: Pitch Type (default FF) and Min Spin/Vel filter; updates chart + mean whiff & row count | Filtered season_table_clean summary rows |
