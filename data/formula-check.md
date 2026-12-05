## Formula check, 2026 — latest week tested: REG-13

Smart steadying settings in config.json: pass 100, rush 25, rec 40, td 400.

### Latest week (REG-13)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 89.00 | 21.63 | 15.81 | 1.38 | 0.17 | 0.0% |
| Games he played | 89.00 | 24.25 | 15.00 | 1.13 | 0.27 | +9.8% |
| Smart | 92.50 | 24.38 | 14.13 | 1.13 | 0.21 | +3.2% |
| Smart+ (tracking) | 95.50 | 23.25 | 15.06 | 1.25 | 0.17 | +0.2% |
| Smart + market (tracking) | 96.50 | 24.00 | 14.13 | 1.13 | 0.17 | -1.1% |
| Claude's formula (upcoming games) | 93.00 | 18.75 | 17.19 | 1.31 | 0.13 | -4.9% |

Average miss per player per game (lower is better). Players scored: Pass yds 2, Rush yds 8, Rec yds 16, Rec 16, TD 15.

### Season so far (REG-3 to REG-13)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 74.85 | 13.93 | 19.44 | 1.53 | 0.45 | 0.0% |
| Games he played | 65.67 | 13.91 | 19.57 | 1.43 | 0.47 | -2.4% |
| Smart | 64.23 | 13.73 | 19.12 | 1.43 | 0.40 | -6.9% |
| Smart+ (tracking) | 63.79 | 13.58 | 19.15 | 1.42 | 0.40 | -7.4% |
| Smart + market (tracking) | 64.75 | 13.70 | 19.12 | 1.43 | 0.40 | -7.0% |
| Claude's formula (upcoming games) | 56.28 | 13.66 | 18.41 | 1.47 | 0.37 | -10.7% |

Average miss per player per game (lower is better). Players scored: Pass yds 324, Rush yds 1414, Rec yds 2275, Rec 2278, TD 1551.

### Smart settings check (season so far, overall vs All team games)

- pass: 50 → -6.9%, 100 → -6.9%, 200 → -6.8%, 400 → -6.7%
- rush: 10 → -6.9%, 25 → -6.9%, 50 → -6.9%, 100 → -6.9%
- rec: 10 → -6.8%, 20 → -6.9%, 40 → -6.9%, 80 → -6.8%
- td: 100 → -6.7%, 200 → -6.9%, 400 → -6.9%, 1000 → -6.9%

Keep the current settings: nothing tried beats them by half a percentage point or more (current -6.9%).

