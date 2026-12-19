## Formula check, 2026 — latest week tested: REG-15

Smart steadying settings in config.json: pass 100, rush 25, rec 40, td 400.

### Latest week (REG-15)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 72.00 | 7.53 | 21.05 | 1.68 | 0.29 | 0.0% |
| Games he played | 75.67 | 8.07 | 22.00 | 1.53 | 0.32 | +3.9% |
| Smart | 79.00 | 8.00 | 21.95 | 1.53 | 0.34 | +5.8% |
| Smart+ (tracking) | 82.67 | 7.60 | 21.53 | 1.68 | 0.33 | +6.4% |
| Smart + market (tracking) | 78.00 | 8.07 | 21.95 | 1.53 | 0.35 | +6.1% |
| Claude's formula (upcoming games) | 56.33 | 4.73 | 21.68 | 1.63 | 0.32 | -9.8% |

Average miss per player per game (lower is better). Players scored: Pass yds 3, Rush yds 15, Rec yds 19, Rec 19, TD 17.

### Season so far (REG-3 to REG-15)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 78.40 | 13.77 | 19.10 | 1.52 | 0.43 | 0.0% |
| Games he played | 67.47 | 13.72 | 19.23 | 1.41 | 0.46 | -2.6% |
| Smart | 66.29 | 13.50 | 18.82 | 1.40 | 0.40 | -6.8% |
| Smart+ (tracking) | 65.69 | 13.37 | 18.83 | 1.40 | 0.39 | -7.3% |
| Smart + market (tracking) | 67.22 | 13.44 | 18.82 | 1.40 | 0.39 | -6.9% |
| Claude's formula (upcoming games) | 57.25 | 13.36 | 18.32 | 1.45 | 0.36 | -10.6% |

Average miss per player per game (lower is better). Players scored: Pass yds 392, Rush yds 1736, Rec yds 2758, Rec 2759, TD 1941.

### Smart settings check (season so far, overall vs All team games)

- pass: 50 → -6.8%, 100 → -6.8%, 200 → -6.7%, 400 → -6.6%
- rush: 10 → -6.8%, 25 → -6.8%, 50 → -6.8%, 100 → -6.8%
- rec: 10 → -6.7%, 20 → -6.7%, 40 → -6.8%, 80 → -6.7%
- td: 100 → -6.6%, 200 → -6.8%, 400 → -6.8%, 1000 → -6.8%

Keep the current settings: nothing tried beats them by half a percentage point or more (current -6.8%).

