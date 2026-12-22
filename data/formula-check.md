## Formula check, 2026 — latest week tested: REG-15

Smart steadying settings in config.json: pass 100, rush 25, rec 40, td 400.

### Latest week (REG-15)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 81.86 | 11.70 | 18.41 | 1.46 | 0.36 | 0.0% |
| Games he played | 62.89 | 11.32 | 18.46 | 1.32 | 0.40 | -4.8% |
| Smart | 61.48 | 11.07 | 18.35 | 1.35 | 0.38 | -6.4% |
| Smart+ (tracking) | 57.95 | 11.08 | 18.38 | 1.32 | 0.38 | -7.9% |
| Smart + market (tracking) | 60.75 | 11.18 | 18.35 | 1.35 | 0.38 | -6.4% |
| Claude's formula (upcoming games) | 66.16 | 11.40 | 18.09 | 1.43 | 0.35 | -5.6% |

Average miss per player per game (lower is better). Players scored: Pass yds 44, Rush yds 187, Rec yds 266, Rec 265, TD 239.

### Season so far (REG-3 to REG-15)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 78.80 | 13.62 | 19.03 | 1.51 | 0.42 | 0.0% |
| Games he played | 66.95 | 13.53 | 19.14 | 1.40 | 0.46 | -2.8% |
| Smart | 65.72 | 13.30 | 18.76 | 1.39 | 0.39 | -6.8% |
| Smart+ (tracking) | 64.78 | 13.19 | 18.77 | 1.39 | 0.39 | -7.5% |
| Smart + market (tracking) | 66.49 | 13.26 | 18.76 | 1.39 | 0.39 | -7.0% |
| Claude's formula (upcoming games) | 58.16 | 13.24 | 18.28 | 1.45 | 0.36 | -10.1% |

Average miss per player per game (lower is better). Players scored: Pass yds 433, Rush yds 1908, Rec yds 3005, Rec 3005, TD 2163.

### Smart settings check (season so far, overall vs All team games)

- pass: 50 → -6.8%, 100 → -6.8%, 200 → -6.8%, 400 → -6.7%
- rush: 10 → -6.8%, 25 → -6.8%, 50 → -6.8%, 100 → -6.8%
- rec: 10 → -6.8%, 20 → -6.8%, 40 → -6.8%, 80 → -6.8%
- td: 100 → -6.7%, 200 → -6.8%, 400 → -6.8%, 1000 → -6.8%

Keep the current settings: nothing tried beats them by half a percentage point or more (current -6.8%).

