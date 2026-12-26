## Formula check, 2026 — latest week tested: REG-16

Smart steadying settings in config.json: pass 100, rush 25, rec 40, td 400.

### Latest week (REG-16)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 76.83 | 9.41 | 18.00 | 1.45 | 0.40 | 0.0% |
| Games he played | 76.50 | 8.88 | 17.63 | 1.27 | 0.42 | -3.0% |
| Smart | 80.00 | 9.03 | 18.20 | 1.31 | 0.42 | -0.6% |
| Smart+ (tracking) | 74.50 | 8.82 | 17.78 | 1.29 | 0.41 | -3.6% |
| Smart + market (tracking) | 79.17 | 8.65 | 18.20 | 1.31 | 0.42 | -1.5% |
| Claude's formula (upcoming games) | 84.17 | 8.47 | 16.61 | 1.35 | 0.38 | -3.8% |

Average miss per player per game (lower is better). Players scored: Pass yds 6, Rush yds 34, Rec yds 49, Rec 49, TD 40.

### Season so far (REG-3 to REG-16)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 78.77 | 13.55 | 19.01 | 1.51 | 0.42 | 0.0% |
| Games he played | 67.08 | 13.45 | 19.12 | 1.40 | 0.46 | -2.8% |
| Smart | 65.91 | 13.23 | 18.75 | 1.39 | 0.39 | -6.8% |
| Smart+ (tracking) | 64.92 | 13.12 | 18.76 | 1.39 | 0.39 | -7.4% |
| Smart + market (tracking) | 66.67 | 13.18 | 18.75 | 1.39 | 0.39 | -6.9% |
| Claude's formula (upcoming games) | 58.51 | 13.16 | 18.25 | 1.45 | 0.36 | -10.0% |

Average miss per player per game (lower is better). Players scored: Pass yds 439, Rush yds 1942, Rec yds 3054, Rec 3054, TD 2203.

### Smart settings check (season so far, overall vs All team games)

- pass: 50 → -6.8%, 100 → -6.8%, 200 → -6.7%, 400 → -6.6%
- rush: 10 → -6.7%, 25 → -6.8%, 50 → -6.7%, 100 → -6.7%
- rec: 10 → -6.7%, 20 → -6.7%, 40 → -6.8%, 80 → -6.7%
- td: 100 → -6.6%, 200 → -6.8%, 400 → -6.8%, 1000 → -6.7%

Keep the current settings: nothing tried beats them by half a percentage point or more (current -6.8%).

