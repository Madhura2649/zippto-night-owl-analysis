# Zippto Night Owl Analysis

Analysis of Zippto's 24x7 night delivery launch (00:00-04:00 IST) across Bengaluru, Mumbai, Hyderabad and Gurugram.

**Live dashboard:** https://madhura2649.github.io/zippto-night-owl-analysis/

## Key findings

- Night orders since launch: 29,343 out of 1,73,726 total orders (16.9%).
- Night contribution margin is **-₹24.36 per order**, compared with **+₹94.88 per order** during the day.
- Hyderabad is the weakest night market at **-₹54.67 per order**, followed by Gurugram at -₹53.49. Bengaluru is closest to break-even at -₹4.69.
- The free-delivery experiment lifted night orders per user by **14.85%** (0.7467 vs 0.6501, p < 0.001).
- The lift faded over time: by week 8, free-delivery and control users ordered at the same rate (0.084 vs 0.084 orders per user), suggesting a novelty effect rather than a lasting habit.
- Free delivery also reduced margin before store cost from ₹59.13 to ₹34.43 per night order.

## Recommendation

Do not scale free night delivery. Focus first on fixing night unit economics in Hyderabad and Gurugram, and push Bengaluru and Mumbai towards break-even, where losses are smallest.

## Files

- `analysis.ipynb` - full analysis notebook
- `dashboard_data.csv` - aggregated data behind the dashboard
- `index.html` - live dashboard
