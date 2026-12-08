## Formula check, 2026 — latest week tested: REG-13

Smart steadying settings in config.json: pass 100, rush 25, rec 40, td 400.

### Latest week (REG-13)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 104.87 | 15.12 | 18.84 | 1.42 | 0.35 | 0.0% |
| Games he played | 88.61 | 14.80 | 18.43 | 1.27 | 0.41 | -2.7% |
| Smart | 90.65 | 14.14 | 17.86 | 1.23 | 0.37 | -6.6% |
| Smart+ (tracking) | 90.77 | 13.83 | 18.02 | 1.25 | 0.36 | -7.3% |
| Smart + market (tracking) | 95.35 | 13.97 | 17.86 | 1.23 | 0.35 | -7.4% |
| Claude's formula (upcoming games) | 81.81 | 13.64 | 18.77 | 1.34 | 0.32 | -9.3% |

Average miss per player per game (lower is better). Players scored: Pass yds 31, Rush yds 153, Rec yds 226, Rec 225, TD 180.

### Season so far (REG-3 to REG-13)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 77.40 | 14.01 | 19.41 | 1.52 | 0.44 | 0.0% |
| Games he played | 67.56 | 13.94 | 19.49 | 1.42 | 0.47 | -2.5% |
| Smart | 66.39 | 13.71 | 19.04 | 1.41 | 0.40 | -7.0% |
| Smart+ (tracking) | 65.98 | 13.55 | 19.07 | 1.41 | 0.40 | -7.4% |
| Smart + market (tracking) | 67.26 | 13.68 | 19.04 | 1.41 | 0.39 | -7.1% |
| Claude's formula (upcoming games) | 58.32 | 13.63 | 18.45 | 1.46 | 0.37 | -10.6% |

Average miss per player per game (lower is better). Players scored: Pass yds 353, Rush yds 1559, Rec yds 2485, Rec 2487, TD 1716.

### Smart settings check (season so far, overall vs All team games)

- pass: 50 → -7.0%, 100 → -7.0%, 200 → -6.9%, 400 → -6.7%
- rush: 10 → -6.9%, 25 → -7.0%, 50 → -7.0%, 100 → -6.9%
- rec: 10 → -6.8%, 20 → -6.9%, 40 → -7.0%, 80 → -6.9%
- td: 100 → -6.8%, 200 → -6.9%, 400 → -7.0%, 1000 → -6.9%

Keep the current settings: nothing tried beats them by half a percentage point or more (current -7.0%).

