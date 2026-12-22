# Entropy Biosensor
Prototype code written in Python to implement sliding window permutation entropy for alarm generation in comparison with average, deviation, and autocorrelation at lag-1 in synthetic RR-interval sequences.

## setup
- 3000-beat synthetic RR series (complexity shift starts at beat 1500, acute drop at 2300)
- 120-beat window for PE (m=3, tau=1), SD, and lag-1 autocorrelation; 30-beat window for rolling mean
- thresholds: baseline mean ± 2 SD (beats 0–1199)
- alarm triggers after P beats in a row outside the limit (P=60 default, also tested 20, 40, 60, 80 across 30 seeds)

## results
P=60 (seed 42 walkthrough + 30 seeds 100–129):
| detector | alarm (seed 42) | lead vs 2300 | median lead (30 seeds) | false alarms (<1500) |
| :--- | :---: | :---: | :---: | :---: |
| permutation entropy (w=120, m=3, tau=1) | 1668 | 632 | 433.0 (~368 s) |1/30|
| 30-beat rolling mean |2374|-74|-73.0 (~-62 s) |0/30|
| 120-beat rolling SD |2382|-82|-83.0 (~-71 s) |5/30|
| 120-beat lag-1 autocorrelation |1760|540|622.5 (~529 s) |4/30|

persistence check (30 seeds):
| P | PE median lead | PE false alarms | mean median lead | mean false alarms |
| :---: | :---: | :---: | :---: | :---: |
| 20 | 482.0 | 5 / 30 | -33.0 | 4 / 30 |
| 40 | 453.0 | 5 / 30 | -53.0 | 0 / 30 |
| 60 | 433.0 | 1 / 30 | -73.0 | 0 / 30 |
| 80 | 413.0 | 0 / 30 | -93.0 | 0 / 30 |

## charts
![chart1](figures/chart1.png)
![chart2](figures/chart2.png)
![chart3](figures/chart3_sensitivity.png)

## license
MIT
