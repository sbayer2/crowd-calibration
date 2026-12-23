# Pre-registered plan — experiment 9: NHL live — crowd or book, and what is Jev agreeing with?

Written 2026-10-06, opening night of the NHL season, before the first game starts. Code: `nhl_live.py`. Scheduler:
`~/Library/LaunchAgents/com.sbayer2.crowd-calibration.nhl.plist`, every 5 minutes.

## Questions
1. **Crowd or book.** In sports, is Polymarket's price its own crowd's judgement, or largely the sportsbook line
   relayed by paid market makers? (Background: the research summary of 2026-10-06. Polymarket pays liquidity
   providers to quote near the midpoint; practitioners say sports quotes are copied from Pinnacle. No study measures
   the share.)
2. **What Jev agrees with.** Jev's answers correlate with Polymarket at about +0.6 (T-001, S-001). Is that agreement
   with the crowd, with the book, or with the reputational prior both start from?

## Data, collected going forward
- **Pinnacle and Matchbook moneylines** (The Odds API, free tier; no history available) at three moments:
  - **early:** once a day, the first tick after 14:00 UTC;
  - **T−60:** 45-70 min before each start-time slot;
  - **T−5:** 1-12 min before.
- **No-vig Pinnacle probability:** p = (1/odds) / Σ(1/odds) over the two teams.
- **Polymarket:** the moneyline matched by team names and start (±3 h). Its 1-minute price history is fetched after the
  games and read at each snapshot's time. The result comes from Polymarket's resolution.
- **Jev:** blind, once per game before it starts. It is told "NHL", "Away vs. Home" (full team names) and the date.
  Two configs from experiment 8: `noul_both`, and `bins_plain` (5-bin likelihood per team, plain wording). One fresh,
  stateless request each.
- **Orientation:** every probability is for the away team, the first-listed side as on Polymarket.

**Sample and stop rule.** All NHL games from 2026-10-06 until 2026-11-05, or until credits run out (guard: at most 16
calls a day, none below 25 credits left). Expected about 400 games. A dated interim count may be logged; claims only
at the end. Games are dropped (and counted) if any of these is missing: a Pinnacle T−5 price, a unique Polymarket
match, a Polymarket price within 10 minutes before the T−5 snapshot time, or a clean result.

## Measures and predictions

**Crowd or book.**
- **C1.** At T−5, Polymarket and Pinnacle (no-vig) agree at rank correlation ≥ 0.95, and mean absolute difference
  ≤ 0.03. Both are sharp, so this is expected either way. It is a calibration check, not evidence of copying.
- **C2. Polymarket adds nothing to Pinnacle at the close.**
  - Method: an out-of-fold logistic model of the result (5 chronological folds) on logit(Pinnacle T−5), with and
    without logit(Polymarket T−5).
  - Prediction: the log-loss difference has a 95% bootstrap CI that includes 0.
  - Mechanism: market makers anchor to the book.
  - Polymarket improving the fit would be evidence of crowd information beyond the book.
- **C3. Polymarket moves toward Pinnacle, not the reverse.**
  - Sample: games where |Polymarket − Pinnacle| ≥ 0.03 at T−60.
  - Measure: how much of that gap each closes by T−5, in signed moves toward the other's T−60 price.
  - Prediction: Polymarket closes more of the gap than Pinnacle (paired bootstrap CI excluding 0).
  - Reported as descriptive if fewer than 30 such games occur.

**What Jev agrees with.**
- **J1. Jev sides with neither.**
  - Partial rank correlations at T−5: ρ(Jev, Polymarket | Pinnacle) and ρ(Jev, Pinnacle | Polymarket).
  - Prediction: both lie within ±0.10.
  - Mechanism: their differences are game-day information and flow, which Jev cannot see.
- **J2. Jev is closer to the early line than the close.**
  - Prediction: ρ(Jev, Pinnacle early) ≥ ρ(Jev, Pinnacle T−5) and ≥ ρ(Jev, Polymarket T−5).
  - Mechanism: the early line is mostly a strength rating; the close adds news.
  - Paired bootstrap CI reported. The effect may be small; a CI including 0 is a null, not support.
- **J3. Jev trails both.** Jev's AUC is below both Pinnacle's and Polymarket's T−5 AUC. Expected from S-001 (NHL Jev
  AUC 0.53-0.54, market 0.645).

## What would change the reading
- If C2 shows Polymarket adding information (CI excluding 0 on the improving side), the crowd contributes beyond the
  book.
- If C3 reverses, with Pinnacle moving toward Polymarket, the book is not simply leading.
- If J1 fails, with Jev's partial correlation with one source above 0.10, Jev shares something specific with that
  source. A positive partial with Pinnacle would suggest Jev learned bookmaker-style valuations in pretraining (the B
  question, to test on pre-cutoff soccer).

## Limits, stated up front
- Two pre-game snapshots cannot resolve minute-by-minute lead-lag.
- Pinnacle odds via The Odds API come "from public website which may incur a delay". The snapshot time is when the call
  was made, not when Pinnacle last moved; each record keeps the bookmaker's `last_update`.
- Polymarket's displayed price is the midpoint, or the last trade if the spread exceeds 10¢.
- Snapshots need the Mac awake. Missed windows are logged, not filled.

## Amendment 2026-10-07 (operational, no change to collection or measures)
- The collector was renamed `nhl_live.py` → `live_odds.py` and given a `--sport` setting, so the same code also runs
  the MLB postseason arm (experiment 10, `docs/PREDICTIONS-MLB.md`).
- The NHL LaunchAgent now runs `live_odds.py --sport nhl tick`; state and data stay in `runs/nhl/`.
- `collect-poly` now retries games whose Polymarket result was not settled yet (for up to 3 days).
- Both arms share one credit balance. If the guard stops calls before 2026-11-05, the cut is reported.

## Amendment 2026-10-07, 15:57 CDT (operational, no change to collection rules or measures)
- The MLB T−5 snapshot for Guardians @ White Sox (20:00 UTC) was missed. The Mac was awake, but no tick completed or logged in the
  window (19:48-19:59 UTC): either timer delays or a tick stalled on the failing hotspot DNS. Recorded as missed.
- From now on both LaunchAgents run every 2 minutes, not 5, giving 5-6 attempts per window. Each run writes a line to
  `runs/<sport>/heartbeat.log`, so gaps can be diagnosed.
- The snapshot windows (T−60: 45-70 min; T−5: 1-12 min) are unchanged.

## Amendment 2026-10-10, 19:20 CDT (operational, no change to collection rules or measures)
- The collector now updates each game's start time from every odds snapshot, not only from the hourly schedule
  refresh. An NCAA football kickoff moved 10 minutes and got no T−5 snapshot (`docs/PREDICTIONS-NCAAF.md`).
- NHL T−5 snapshots are timed against the scheduled start (for example 18:10 CDT), and the puck often drops 5-6
  minutes later. Lead times are measured from the scheduled start, as before.

## Amendment 2026-10-13, 19:04 CDT (operational: the daily call cap; no change to windows or measures)
- The guard's daily cap rose from 16 to 24 odds calls per sport per UTC day (`DAILY_CAP` in `live_odds.py`).
- Why: on 2026-10-13 the 16 NHL games started every 15 minutes from 17:10 to 20:10 CDT, so their windows did not
  share calls. The cap was reached at about 18:15 CDT and the guard skipped calls until the UTC day reset (19:00 CDT).
- Lost to the cap, recorded as missed:
  - T−5: St Louis @ Ottawa (18:40 CDT) and Vancouver @ NY Islanders (18:55 CDT).
  - T−60: Minnesota @ Winnipeg (19:25 CDT) and Colorado @ Dallas (19:40 CDT).
- The change was made at 19:04 CDT, after those windows had closed, so no snapshot was recovered.
- Budget: about 13 credits a day across NHL and MLB against 376 left, so 24 still fits 2026-11-05. The 25-credit
  floor is unchanged.

## Amendment 2026-10-17, 09:50 CDT (drop rule for postponed games)
- A postponed game's original listing is dropped and counted. The rescheduled game counts under its new start. A
  suspended game keeps its original listing. Full rule: the same-dated amendment in `docs/PREDICTIONS-MLB.md`. No
  NHL game has been postponed so far.

## Amendment 2026-10-18, 14:00 CDT (operational: credit guard)
- The guard now reads the credits left on the shared key from the newest snapshot of any sport, not from this arm's own
  last call, which could be hours old. The floor (25) and the daily cap (24) are unchanged.
- Until 11-06, the NCAA football arm also leaves 12 credits a day for this arm and the other arm. See the same-dated
  amendment in `docs/PREDICTIONS-NCAAF.md`.

## Amendment 2026-10-20, 10:30 CDT (analysis code and missed windows; written before any measure was computed)
- **Analysis code:** `analyze_live.py` scores experiments 9, 10 and 12 together, tested on synthetic data
  (`tests/test_analyze_live.py`). Until collection closes it is run on real data only as `counts` (usable games and
  drop reasons); the measures run once, at the end (ADC-013). The choices this plan leaves open are fixed in the
  script's docstring. The main ones:
  - The start is the last listing taken before that start; the Odds API overwrites a live game's start with the actual
    puck drop.
  - T−5 is the latest Pinnacle-priced snapshot 1-12 minutes before; T−60 the one 45-70 minutes before that is closest
    to 60; early the latest early snapshot.
  - Both Jev configs are scored, each with its own verdict.
  - Bootstrap: 2000 resamples, seed 7.
  - C3 counts the share of the T−60 gap closed.
- **Missed windows not recorded before** (from the logs; counts only):
  - 10-07 evening: Colorado @ Winnipeg and Pittsburgh @ Washington have no T−5 snapshot (the hotspot DNS failures
    of that day).
  - 10-13, about 20:30-22:15 CDT: every odds call failed on a network outage, so Calgary @ Anaheim, Edmonton @ Los
    Angeles and Boston @ San Jose have no T−5.
- **Count on 10-20:** 89 usable NHL games; dropped: 7 without a Pinnacle T−5 (the two T−5s lost to the 10-13 cap,
  already recorded, and the five above) and 1 without a Polymarket price within 10 minutes of T−5 (Florida @ Los
  Angeles, 10-07).

## Amendment 2026-11-17, 09:20 CST (stop date extended to 2026-12-05; written before any NHL measure was computed)
- **Decision (the user's, ADC-015):** the sample is every NHL game from 2026-10-06 to 2026-12-05, the day NCAA football
  and NBA close. Everything else is unchanged: the windows, the drop rules, the measures, the predictions, the verdict
  rules and the analysis code (`NHL_DAYS` in `analyze_live.py` is the only edit). The NHL+MLB pooled test of C2 and J1
  runs once, after 12-05.
- **What had been seen:** only `counts` (usable games and drop reasons) for NHL, never a measure. The MLB report
  (M-001) was run on MLB alone (ADC-017).
- **Why:** the 11-05 sample is 193 usable games, about half the 400 the plan expected (ADC-015). The collector kept
  running after 11-05 with the same code, so 11-06 to 11-16 is already collected the same way.
- **Count on 11-17:** 253 usable games (193 to 11-05, 60 from 11-06 to 11-16). Dropped: 35 without a Pinnacle T−5 (11
  after 11-05: the Mac was shut down on the evenings of 11-09 and 11-10, plus DNS failures) and 1 without a Polymarket
  price at T−5. Projection at about 7 games a day and 85% usable: about 360 usable by 12-05.
- **Budget:** about 7 credits a day for NHL. 325 credits are left and the key resets to 500 on 12-01, so the extension
  costs about 130 credits and fits. The guard (floor 25, cap 24 a day) is unchanged.

## Amendment 2026-12-23, 17:30 CST (Polymarket price-history source; operational, written before any 9b measure was computed)
- **Event.** Polymarket retired `clob.polymarket.com/prices-history` around 2026-12-10 (HTTP 410: "CLOB price history
  has been retired"). Every daily collect from then until 12-23 failed, so no game after about 12-08 had its
  Polymarket history or result stored. The last successful collect left 420 games matched.
- **Change (approved by the user, 12-23).** `collect-poly` now reads the replacement,
  `data-api.polymarket.com/v2/prices-history` (`tokenId`, `start`, `end`, `bucketSeconds=60`). The stored record is
  unchanged: the same 1-minute `[{t, p}]` series over the same range (30 hours before the start, to the start), the
  same result field, and the same matching rule.
  - **Timing check.** Each point is the price at the start of its minute. In 35 5-minute buckets of stored CLOB
    histories where the price moved inside the bucket, the new price equalled the old price at the bucket's start
    27 times and at its end 6 times. So a point at t carries no later information, as before.
  - **Raw points dropped.** Only true 1-minute buckets (`resolution_seconds` 60) are kept. The API appends raw points
    at the range's end, and on a resolved market one can carry the settlement price (seen: 1.0 at 18:59:11 before a
    19:00 start). None of the 420 stored CLOB histories ends in a 0 or 1 price.
- **Retention limit.** The replacement keeps 1-minute buckets for about 7 days; on 12-23 games from 12-16 on had them,
  games from 12-14 did not. A game with no 1-minute history is not written and stays open for retry. Whether to use
  the 5-minute buckets for the 12-06 to 12-15 games is not decided; it is the user's decision.
- **Effect.** The run on 12-23 matched 49 more games (469 matched), and 62 had no 1-minute history. Experiment 9 is
  unchanged at 341 usable. 9b went from 0 to 34 usable. Only `counts` has been run.
- **Found, not fixed.** 5 games from 12-20 to 12-23 found no Polymarket candidate. Polymarket now names two teams
  "St. Louis Blues" and "Montreal Canadiens", while The Odds API uses "St Louis Blues" and "Montréal Canadiens", so the
  substring rule fails. Any matching change waits for the user.

## Amendment 2026-12-23, 18:00 CST (Polymarket name matching without accents or periods; operational)
- **Case.** The 5 games in the amendment above (12-20 to 12-23) found no candidate. Polymarket now lists "St. Louis
  Blues" and "Montreal Canadiens", while The Odds API lists "St Louis Blues" and "Montréal Canadiens", so the substring
  test failed. Earlier games matched while Polymarket used other forms of the names.
- **Fix (approved by the user, 12-23).** `team_in` in `live_odds.py` compares both names with accents and periods
  removed ("Montréal" -> "Montreal", "St. Louis" -> "St Louis"). All the other conditions are unchanged: a start within
  3 hours, both teams in away/home order, exactly one candidate, and the 10-18 state-tag rule. The rule is general and
  applies to every arm `live_odds.py` serves. It only widens matching, and games already matched are not re-matched.
- **Effect.** All 5 games matched their markets (the titles agree with both teams and the date), with 474 of 474
  matched. No game matched before this change has a different market now. 9b went from 34 to 39 usable; experiment 9
  is unchanged at 341. Only `counts` has been run. As with the 10-18 fix, this was written after the games' results
  existed, and the results are Polymarket's own resolutions.

## Amendment 2026-12-23, 18:30 CST (5-minute Polymarket history for 9b games whose 1-minute history expired)
- **Decision (the user's, 12-23).** For 9b games whose 1-minute history had expired before the 12-23 switch, the
  5-minute buckets of the same API are used. A one-off command, `live_odds.py --sport nhl collect-poly-5m`, fetches
  them for games from 2026-12-06 (`POLY_5M_FROM`) that still had no record. Each record carries `"bucket_s": 300`.
  Nothing else changes: the 30-hour range, the price taken at each bucket's start, the result, the matching, and the
  10-minute staleness rule at T−5.
- **Scope.** Only 9b games. Experiment 9 (to 12-05) is left as collected: its 2 games with a T−5 but no Polymarket
  record stay dropped ("no unique Polymarket match"), so every experiment-9 price comes from 1-minute data.
- **Effect.** 50 games got 5-minute records (12-06 to 12-15), with 524 of 524 matched. Most of them have no Pinnacle T−5
  (the Mac was off on those evenings), so 9b went from 39 to 40 usable. Only `counts` has been run.
- How 9b's analysis treats the 5-minute records (pooled, or also reported without them) is set in the 9b amendment.

## Amendment 2026-12-23, 19:30 CST (Experiment 9b: the replication sample, and what counts as replicated)
Written after experiment 9's report was run (12-23), and before any 9b measure was computed. On 9b only `counts` has
been run: 40 usable games through 12-22. ADC-019 asked for this amendment before 12-06, so it is 17 days late. The
collector ran unchanged over that period, apart from the three operational amendments above.
- **Sample.** Every NHL game from 2026-12-06 to 2027-04-10 (US Central date), with the same collector, snapshot
  windows, drop rules, measures (C1-C3; J1-J3 for both Jev configs), predictions and code as experiment 9
  (`NHL_9B_DAYS` in `analyze_live.py`). Scored once, after 04-10. Never pooled with experiment 9 or another sport, and
  not part of J4.
- **What counts as replicated (the user's decision, 12-23).** Each measure gets two columns. There is no overall
  pass/fail and no count threshold.
  1. **Verdict match:** under the same pre-registered rule, 9b gives the same verdict as experiment 9.
  2. **Estimate consistency:** this is checked for every estimate behind the verdict:
     - C1: ρ and MAD.
     - C2 and C3: the difference.
     - J1: both partial correlations.
     - J2: early minus each closing correlation.
     - J3: Jev's AUC minus each source's.

     The 9b minus 9 difference gets a normal-approximation 95% CI, with each sample's standard error taken as its
     bootstrap CI width / 3.92. The estimate is consistent if that CI includes 0. A measure is consistent if all its
     estimates are.

  A measure that is descriptive in either sample is shown but not judged. C3 is descriptive in experiment 9: no game
  had a T−60 gap of 0.03 or more, and the largest was 0.027.
  - **Why two columns:** a verdict can flip at a CI edge by chance. In a synthetic world with the same mechanism in
    both samples, C2 read "Polymarket worse out of fold" in 9 and "no difference" in 9b, while its estimates were
    consistent. The second column separates that case from a real difference.
- **Experiment 9 must not move.** The April run recomputes experiment 9. It must equal the saved report,
  `docs/reports/live-2026-12-23.json` (committed). A mismatch is reported in the output (`exp9_vs_reference`) and is
  never written over the reference. On 12-23 the updated code reproduced the reference exactly, for every sport, the
  pooled test and J4. Experiment 9's numbers come before 9b's in the shared random stream, so scoring 9b cannot change
  them. A synthetic test checks this.
- **5-minute records.** The 9b games priced from 5-minute buckets (18:30 amendment) are included, as decided. Their
  number is reported (`bucket_5m`).
- **Losses are infrastructure, recorded and not adjusted.**
  - Experiment 9's 52 missing T−5s through 11-19 were all on the collector side: the Mac asleep or off 26, DNS
    failures on a phone hotspot 21, the daily cap 1, outside the window 4. None was Pinnacle pulling a line, and the
    losses cluster by evening, not by game.
  - The same causes account for 9b's losses so far. The Mac was off on most evenings from 12-01 to 12-17, and on
    12-05 to 12-08 and 12-10 to 12-13.
- **Jev drift.** The gateway alias `typesafe-ai/jev` cannot be pinned. Any drift over the season is part of 9b, and it
  is recorded, not adjusted.
- **Expected size.** About 7 games a day for 108 days, about 750 games. Usable games depend on the Mac being on during
  game evenings: about 650 at the 12-18 to 12-21 rate, or about 150 at the 12-01 to 12-17 rate.
- **Budget.** NHL uses about 230 credits a month against 500; the guard is unchanged.
