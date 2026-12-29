# NFL Big Data Bowl 2027

# Does 10 Hz Combine Tracking Beat the Stopwatch? Translating Drills to NFL Play

## Summary

We link 10 Hz Combine tracking to regular-season NFL game tracking and play outcomes for 510 prospects (2023–2025), and ask what it adds to Combine evaluation that a stopwatch cannot. It adds a **measurement**, not a **prediction**.

- **Measurement.** Peak speed from the 40-yard dash is highly repeatable (r = 0.985 between a player's two attempts) and directly comparable with in-game speed. Players reach 72% (offensive linemen) to 87% (defensive backs) of their Combine speed in games, but one game's top speed is mostly situational (19% player-specific), so these references are season-level, not weekly.
- **Prediction.** We found no detectable improvement from tracking, or from the traditional tests, over draft slot: not for receiver separation (56 receivers), not for games started (418 players; gains above about 0.004 log-loss per game are ruled out, against 0.117 for draft slot), and not for the few repeatable position-drill measures.
- **Measurement quality.** Most position drills could not be assessed because too few players had a second attempt. We recommend recording at least two attempts per drill.

## 1. Question

The challenge asks where tracking "adds context" to traditional drill times. We turn this into three questions:

1. **Translation of movement.** Does Combine speed appear in games, and how much of it?
2. **Translation to outcomes.** Does it improve predictions of on-field outcomes beyond draft slot?
3. **Measurement quality.** Which Combine measures are repeatable enough to support 1 and 2?

## 2. Data and design

We used the competition files only. Speed was derived from `x, y` (Savitzky–Golay filter); it matches the provided speed column (ratio 1.00 at the Combine and in game plays). Of 510 prospects, 418 have a tracked 40-yard speed; 267 also have at least 8 regular-season games.

Each part has one primary test fixed before results were viewed; later additions are labelled **POST HOC** (Section 6). Intervals are 95% player-level bootstraps; models are validated leave-one-draft-class-out or by repeated 5-fold cross-validation.

Log-loss measures prediction error (lower is better); we report the gain of each model over a baseline, so positive gains are better. R² is the share of variance explained.

## 3. Results

### 3.1 Speed carries into games

![Figure 1](figA_combine_vs_game_speed.png)

*Figure 1. Combine vs. game top speed.*

Within position, Combine top speed rank-correlates with game top speed (Table 1): clearly for DL (0.66) and WR (0.50), weakly for OL (0.27), and not distinguishably from zero for DB and TE. Beyond position and weight, Combine speed adds 1.6 R² points (95% CI 0.5 to 2.7), or 11.4% of the remaining variance (3.9% to 19.1%).

**Table 1. Combine vs. game top speed (game = 90th percentile of per-game maximum).** DL here means DE/DT/NT.

| Position | n | Spearman r (95% CI) | Game speed as % of Combine (95% CI) |
| --- | --- | --- | --- |
| DB | 57 | 0.24 (−0.04, 0.49) | 87.2 (86.3–88.1) |
| WR | 63 | 0.50 (0.31, 0.65) | 86.6 (86.0–87.3) |
| LB | 14 | 0.56 (0.03, 0.87) | 80.8 (78.3–83.1) |
| TE | 24 | 0.26 (−0.20, 0.62) | 80.1 (78.6–81.5) |
| DL | 51 | 0.66 (0.47, 0.78) | 76.4 (75.3–77.6) |
| OL | 56 | 0.27 (0.01, 0.51) | 71.7 (70.0–73.2) |

![Figure 2](figB_speed_realization.png)

*Figure 2. Share of Combine speed reached in games.*

Low-usage players have fewer chances to sprint, so we repeated the analysis for players at or above their position's median plays per game (**POST HOC**). Ratios barely moved (DB 87.8% vs. 87.2%; OL 73.1% vs. 71.7%) and positions kept their order, although plays per game correlates 0.26–0.67 with game top speed within position.

### 3.2 Speed does not buy detectable separation

Of 82 receivers, 62 have at least 30 vertical and 30 short routes, and 56 of them have a Combine speed. We compared each receiver with himself: adjusted separation on vertical routes minus short routes, adjusting for route, man/zone coverage, formation, alignment, cushion, down and distance.

**Table 2. Change in separation per +1 SD of Combine speed (yards).**

| Specification | n | Estimate (95% CI) |
| --- | --- | --- |
| Vertical minus short (primary) | 56 | −0.022 (−0.121, 0.061) |
| Vertical routes only | 56 | 0.038 (−0.017, 0.083) |
| Short routes only | 56 | 0.054 (−0.015, 0.147) |
| POST HOC: CROSS counted as vertical | 57 | 0.015 (−0.052, 0.089) |
| POST HOC: no cushion adjustment | 56 | −0.031 (−0.134, 0.055) |

For the primary contrast, effects above about 0.06 yards per SD are ruled out. The contrast is noisy (split-half reliability 0.30), so smaller effects remain possible.

Receivers also use only part of their speed on routes. Between snap and throw they reach 49% (slants) to 69% (crosses) of Combine top speed, and 33% on screens. Slants, flats and screens are thrown sooner (median 1.5–2.2 s, against 2.6–3.0 s for the other routes) and receivers need time to accelerate, so we also measured the first 2.0 s after the snap (**POST HOC**; plays thrown after at least 2.0 s): crosses, corners, gos and posts reach 62.0–63.7%, against 46.4–56.5% for slants, hitches, outs and ins (Figure 3).

![Figure 3](figC4_route_speed_fixed_window.png)

*Figure 3. Route speed as % of Combine speed, snap-to-throw vs. first 2.0 s (FLAT and SCREEN omitted: fewer than 15 receivers).*

![Figure 4](figC2_slopes.png)

*Figure 4. Separation slopes.*

### 3.3 Combine measures do not detectably beat draft slot for career outcomes

Outcome: regular-season games started out of games available since the draft (1–3 seasons), for 418 players. Models include draft class and position; Combine measures are standardized within position. Traditional tests are the 40-yard time, 10-yard split, vertical and broad jump; tracking is 40-yard peak speed and peak acceleration.

**Table 3. Gain in out-of-fold log-loss per game available (positive is better).**

| Comparison | Gain (95% CI) |
| --- | --- |
| Draft slot + weight, beyond class + position | 0.1169 (0.0902, 0.1447) |
| **Tracking beyond traditional tests (primary)** | −0.0001 (−0.0039, 0.0037) |
| Traditional tests beyond draft slot | −0.0032 (−0.0083, 0.0008) |
| Tracking beyond draft slot | −0.0001 (−0.0039, 0.0039) |
| Ten position-drill measures beyond tracking and tests | −0.0033 (−0.0103, 0.0034) |
| POST HOC, without draft slot: tests beyond class + position + weight | 0.0112 (−0.0030, 0.0246) |
| POST HOC, without draft slot: tracking beyond class + position + weight | 0.0116 (−0.0009, 0.0238) |
| POST HOC, without draft slot: tracking beyond tests | −0.0002 (−0.0056, 0.0051) |

Draft slot cuts log-loss from 0.539 to 0.422. Adding tests or tracking does not improve it: every upper confidence bound for tests and tracking is below 0.004, about 3% of draft slot's gain. A second outcome (snaps per season) agrees: draft slot adds 34.9 R² points; Combine measures stay within −2.5 to 1.6. Tracking adds no detectable improvement over the stopwatch, with or without draft slot.

![Figure 5](fig6_scale_draft_vs_combine.png)

*Figure 5. What draft slot adds vs. what Combine measures add (positive is better).*

The draft follows the Combine, so draft slot may already contain Combine information. Without it, Combine measures add about 0.011, but intervals include zero. We cannot tell whether the information is priced in or absent.

### 3.4 Defensive line, and position drills

**Table 4. Defensive line, gain over the draft-slot baseline.**

| Outcome (n) | Tests | Tracking |
| --- | --- | --- |
| Pressure, log-loss per snap (32) | 0.0009 (−0.0003, 0.0020) | −0.0011 (−0.0025, −0.0000) |
| Get-off time, R² points (62) | 1.6 (−13.1, 15.2) | −5.5 (−21.9, 8.3) |

Here DL includes edge-rushing OLBs. Only 32 rookies had 150 pass snaps lined up on the line, and get-off time varies by alignment (edge 0.897 s, interior 1.047 s) and formation. Intervals about 30 R² points wide make this inconclusive, not null. Using all regular seasons (50 players; POST HOC) gives the same picture, though the tracking estimate changes sign (0.0005, 95% CI −0.0000 to 0.0011).

For position drills we first audited repeatability without looking at outcomes. Of 55 drills, only 16% had 30 or more players with two attempts. Twelve of 220 drill-by-metric measures met our rule (two attempts for 30 or more players, retest r of at least 0.40, more than half of the position group), including the 40-yard dash (speed r = 0.98), DB back-pedal transitions (peak braking r = 0.77), the DL pass-rush drill (r = 0.64) and the OL pass-rush drop (r = 0.53). Shuttle and 3-cone were run by only 45% and 39% of their main position group. Pass-pro mirror, with 121 OL participants, had no player with two attempts. No route drill reached 30 players with two attempts (at most 29; agreement was high, 0.36–0.85, in the five with 10 or more), and for the one route recorded in both directions (post-corner, 65 players) left–right agreement was low (speed r = 0.23, braking −0.10). The ten eligible non-40-yard measures added no detectable improvement for career outcomes (Table 3). The DL pass-rush drill did not predict get-off (+1 SD: −0.002 s, 95% CI −0.017 to 0.015; 62 players) or pressure (32 players: −0.0012, −0.0033 to 0.0004).

### 3.5 Weekly use: one game is mostly situational

A staff could use Table 1 week to week only if a single game's top speed were a stable player trait. It mostly is not: after removing position means, 19% of its variance is player-specific (intraclass correlation 0.19; 95% CI 0.16–0.23; 15% after adjusting for plays). A reliable baseline (reliability 0.80) needs about 17–24 games (11 for WR, 13 for DL, 33–61 for OL, TE, LB and DB). A flag for a game 1.0 yd/s below a player's own median fires in 11% of games (19% of low-usage games, 3% of the others). These are season-level baselines, not weekly monitors.

## 4. What teams can use

- **Speed-use baselines.** Table 1 and Figure 2 give position-specific references for how much Combine speed players reach in games, which puts a player's in-game top speed in context. They are descriptive, season-level baselines (Section 3.5): we did not validate them against performance or availability, and game top speed rises with usage.
- **Route design.** Crossing routes use as much speed as vertical routes at equal time (Figure 3), while slants use the least.
- **Evaluation.** Draft slot is a strong prior for playing time. We rule out large incremental value from 40-yard tracking, but not small value.
- **Scope.** The challenge also suggests route-running and trench examples. We tested route running only through 40-yard speed and separation (Table 2), and trench play through DL outcomes (Table 4), the DL pass-rush drill (Section 3.4) and ten repeatable position-drill measures related to career outcomes (Table 3); no position-drill measure was tested against separation. Several drills, such as pass-pro mirror, had no repeated attempts. Our results should not be read beyond the positions and measures shown.

**Why some goals were out of reach.** Position drills were mostly recorded once per player (84% of drills lacked 30 players with two attempts, and no route drill reached 30). The cohort has 510 players with one to three seasons of play. Outcome metrics exist mainly for pass catchers (separation), pass rushers (pressure, get-off) and pass blockers (pressure allowed); we did not analyze defensive-back, linebacker, tight-end or running-back outcomes. The Combine tracking tables hold only players and the ball (no drill-marker geometry).

## 5. Recommendations for the Combine protocol

1. **Record at least two attempts for every position drill.**
2. **Publish per-drill repeatability**, so users know which measures can bear weight (40-yard speed r = 0.98, shuttle 0.37).
3. **Standardize drill names.** Both `PASS_PRO-MIRROR_DRILL` and `PASS_PRO_MIRROR_DRILL` appear.
4. **Raise participation in agility drills** (under half coverage).

## 6. Limitations and post hoc analyses

- Samples are small, and only players with enough games, snaps or routes enter, which may relate to draft slot. Players without a 40-yard time started 25.6% of available games vs. 23.0%.
- Game top speed depends on opportunity. Separation is measured at the throw and ignores quarterback, protection and target choice; route assignment is not random; receiver speeds span a narrow range.
- POST HOC analyses: usage control (Section 3.1); fixed 2.0 s window, CROSS regrouping and cushion check (3.2); exclusion of the one player whose games exceeded the 17-game-per-season window by one (results unchanged); the no-draft-slot models (3.3); and the all-seasons pressure sample and left–right route audit (3.4).
- No multiplicity correction is applied; read intervals, not p-values.

## 7. Reproducibility

One Kaggle notebook reproduces every number from the competition data with fixed seeds and writes no player-level tables: **[Public Kaggle notebook](PASTE_NOTEBOOK_URL_HERE)**
