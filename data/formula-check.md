## Formula check, 2026 — latest week tested: REG-14

Smart steadying settings in config.json: pass 100, rush 25, rec 40, td 400.

### Latest week (REG-14)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 99.33 | 5.50 | 14.00 | 1.27 | 0.27 | 0.0% |
| Games he played | 35.33 | 7.00 | 12.40 | 1.20 | 0.32 | -7.3% |
| Smart | 20.67 | 7.17 | 13.67 | 1.13 | 0.27 | -12.4% |
| Smart+ (tracking) | 28.00 | 7.33 | 13.73 | 1.27 | 0.25 | -9.8% |
| Smart + market (tracking) | 22.00 | 7.00 | 13.67 | 1.13 | 0.23 | -15.6% |
| Claude's formula (upcoming games) | 27.33 | 2.50 | 17.47 | 1.47 | 0.18 | -24.2% |

Average miss per player per game (lower is better). Players scored: Pass yds 3, Rush yds 12, Rec yds 15, Rec 15, TD 13.

### Season so far (REG-3 to REG-14)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 77.59 | 13.95 | 19.37 | 1.52 | 0.44 | 0.0% |
| Games he played | 67.28 | 13.89 | 19.45 | 1.42 | 0.47 | -2.6% |
| Smart | 66.01 | 13.66 | 19.01 | 1.41 | 0.40 | -7.1% |
| Smart+ (tracking) | 65.66 | 13.51 | 19.04 | 1.41 | 0.39 | -7.5% |
| Smart + market (tracking) | 66.88 | 13.63 | 19.01 | 1.41 | 0.39 | -7.2% |
| Claude's formula (upcoming games) | 58.06 | 13.55 | 18.45 | 1.46 | 0.37 | -10.7% |

Average miss per player per game (lower is better). Players scored: Pass yds 356, Rush yds 1571, Rec yds 2500, Rec 2502, TD 1729.

### Smart settings check (season so far, overall vs All team games)

- pass: 50 → -7.1%, 100 → -7.1%, 200 → -7.0%, 400 → -6.9%
- rush: 10 → -7.1%, 25 → -7.1%, 50 → -7.1%, 100 → -7.1%
- rec: 10 → -6.9%, 20 → -7.0%, 40 → -7.1%, 80 → -7.0%
- td: 100 → -6.9%, 200 → -7.0%, 400 → -7.1%, 1000 → -7.0%

Keep the current settings: nothing tried beats them by half a percentage point or more (current -7.1%).

