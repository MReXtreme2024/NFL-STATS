## Formula check, 2026 — latest week tested: REG-12

Smart steadying settings in config.json: pass 100, rush 25, rec 40, td 400.

### Latest week (REG-12)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 97.68 | 11.91 | 17.50 | 1.37 | 0.41 | 0.0% |
| Games he played | 79.21 | 12.10 | 17.84 | 1.32 | 0.43 | -2.8% |
| Smart | 78.08 | 12.43 | 17.58 | 1.32 | 0.39 | -4.8% |
| Smart+ (tracking) | 75.84 | 12.60 | 17.58 | 1.30 | 0.39 | -5.4% |
| Smart + market (tracking) | 79.92 | 12.71 | 17.58 | 1.32 | 0.39 | -4.1% |
| Claude's formula (upcoming games) | 51.84 | 13.28 | 17.63 | 1.33 | 0.37 | -9.7% |

Average miss per player per game (lower is better). Players scored: Pass yds 38, Rush yds 174, Rec yds 253, Rec 253, TD 209.

### Season so far (REG-3 to REG-12)

| Option | Pass yds | Rush yds | Rec yds | Rec | TD | Overall vs All team games |
|---|---:|---:|---:|---:|---:|---:|
| All team games | 74.76 | 13.89 | 19.46 | 1.53 | 0.45 | 0.0% |
| Games he played | 65.53 | 13.85 | 19.60 | 1.44 | 0.48 | -2.5% |
| Smart | 64.06 | 13.67 | 19.16 | 1.43 | 0.40 | -7.0% |
| Smart+ (tracking) | 63.59 | 13.52 | 19.18 | 1.42 | 0.40 | -7.4% |
| Smart + market (tracking) | 64.56 | 13.64 | 19.16 | 1.43 | 0.40 | -7.1% |
| Claude's formula (upcoming games) | 56.06 | 13.63 | 18.42 | 1.47 | 0.37 | -10.7% |

Average miss per player per game (lower is better). Players scored: Pass yds 322, Rush yds 1406, Rec yds 2259, Rec 2262, TD 1536.

### Smart settings check (season so far, overall vs All team games)

- pass: 50 → -7.0%, 100 → -7.0%, 200 → -6.9%, 400 → -6.7%
- rush: 10 → -7.0%, 25 → -7.0%, 50 → -7.0%, 100 → -6.9%
- rec: 10 → -6.9%, 20 → -6.9%, 40 → -7.0%, 80 → -6.9%
- td: 100 → -6.8%, 200 → -6.9%, 400 → -7.0%, 1000 → -6.9%

Keep the current settings: nothing tried beats them by half a percentage point or more (current -7.0%).

