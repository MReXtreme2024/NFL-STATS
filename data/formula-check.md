## Formula check, 2026 — latest week tested: REG-14

Smart steadying settings in config.json: pass 100, rush 25, rec 40, td 400.

### Latest week (REG-14)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 88.72 | 12.07 | 15.94 | 1.42 | 0.35 | 0.0% |
| Games he played | 65.94 | 12.08 | 16.43 | 1.27 | 0.41 | -3.0% |
| Smart | 64.28 | 11.95 | 16.44 | 1.30 | 0.37 | -5.4% |
| Smart+ (tracking) | 61.39 | 12.18 | 16.26 | 1.29 | 0.37 | -6.4% |
| Smart + market (tracking) | 65.97 | 11.70 | 16.44 | 1.30 | 0.37 | -5.9% |
| Claude's formula (upcoming games) | 46.83 | 11.59 | 16.78 | 1.44 | 0.34 | -9.4% |

Average miss per player per game (lower is better). Players scored: Pass yds 36, Rush yds 162, Rec yds 254, Rec 253, TD 208.

### Season so far (REG-3 to REG-14)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 78.45 | 13.83 | 19.09 | 1.51 | 0.43 | 0.0% |
| Games he played | 67.41 | 13.77 | 19.21 | 1.41 | 0.46 | -2.6% |
| Smart | 66.20 | 13.55 | 18.80 | 1.40 | 0.40 | -6.9% |
| Smart+ (tracking) | 65.56 | 13.42 | 18.81 | 1.40 | 0.39 | -7.4% |
| Smart + market (tracking) | 67.14 | 13.49 | 18.80 | 1.40 | 0.39 | -7.0% |
| Claude's formula (upcoming games) | 57.25 | 13.44 | 18.30 | 1.45 | 0.36 | -10.6% |

Average miss per player per game (lower is better). Players scored: Pass yds 389, Rush yds 1721, Rec yds 2739, Rec 2740, TD 1924.

### Smart settings check (season so far, overall vs All team games)

- pass: 50 → -6.9%, 100 → -6.9%, 200 → -6.8%, 400 → -6.7%
- rush: 10 → -6.9%, 25 → -6.9%, 50 → -6.9%, 100 → -6.9%
- rec: 10 → -6.8%, 20 → -6.8%, 40 → -6.9%, 80 → -6.8%
- td: 100 → -6.7%, 200 → -6.9%, 400 → -6.9%, 1000 → -6.9%

Keep the current settings: nothing tried beats them by half a percentage point or more (current -6.9%).

