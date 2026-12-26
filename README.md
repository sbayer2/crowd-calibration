# crowd-calibration

**Does a language model know what the crowd knows? And who is "the crowd" in a prediction market?**

[Jev](https://docs.typesafe.ai) (TypeSafe's System One) answers structured questions (yes/no, choice, score) with
probabilities. This project asks Jev about real Polymarket events **without showing it the price**, then compares its
answers with the market and with what actually happened. Every experiment is pre-registered (predictions committed
before any data), run on fresh, independent Jev calls, and recorded in `tests/FINDINGS.md`, including the predictions
that failed.

## Is Polymarket's sports price the crowd or the bookmaker? (experiments 9, 10, 12, 13 and 14: closed; 9b running)

**Answer (scored 2026-12-23, L-001 to L-003): the bookmaker's.**
- **NHL and college football:** Polymarket's closing price is Pinnacle's no-vig price to within about 1 point
  (ρ 0.997-0.999). It adds nothing to Pinnacle out of fold (pooled n = 484).
- **No disagreement to test:** an hour before the start the two never differed by 3 points, so the test of who
  follows whom never had a case.
- **NBA:** Kalshi and Polymarket are interchangeable.
- **Spreads and totals:** three days out, the exchanges' lines sit within a third of a point of the book's.
- **Jev:** blind Jev trails every market and sides with none. Its agreement with the market is higher in college
  football (ρ about 0.6) than in the NHL and NBA (0.3-0.4), as predicted from reputation-driven strength gaps; the
  mechanism itself was not measured.

### Kalshi and Polymarket against the book: what was measured, and how to read it

| Exchange and market | Compared directly with Pinnacle? | Result |
|---|---|---|
| Polymarket moneylines (NHL, college football, MLB) | Yes, 484 games (L-001, M-001) | Within about 1 percentage point of Pinnacle's no-vig price. Adds nothing out of fold. Never 3 points apart an hour before the start. |
| Kalshi spreads and totals, college football, three days out | Yes, 111 games (L-002) | Within about 0.3 points of Pinnacle's line (r 0.9994), and no more accurate against the final score. |
| Kalshi moneylines, NBA | **No.** That arm had no sportsbook (L-003) | Equal to Polymarket to within half a point (ρ 0.999). |

- **Kalshi:** the evidence for the book's price is direct for spreads and totals. For moneylines it is indirect:
  Kalshi equals Polymarket in the NBA, and Polymarket equals Pinnacle in the other sports.
- **The exchanges are not sportsbooks.**
  - On Kalshi and Polymarket, traders take each other's sides.
  - A sportsbook sets its own line, takes the other side of every bet, and builds its margin into the odds.
- **What their sports prices carry:** the sharp book's line without the margin. The match is to Pinnacle's no-vig
  price.
- **Where the crowd is:** it exists, but upstream. Pinnacle's line moves on sharp bettors' money, and the exchanges
  relay that price rather than adding information of their own.
- **The likely mechanism** is market makers quoting off sportsbook lines (Polymarket pays liquidity rewards for
  quoting). It is not measured here.

**Where the data stop.**
- **Copying vs. convergence:** agreement cannot by itself separate copying from two efficient markets reaching the
  same answer.
  - The C2 null and the absence of any divergence are what copying predicts.
  - The direct test of who moves first (C3) never had a case.
- **Sports only:** where there is no book to follow, the crowd carried its own information. That covers pop culture
  (K-001) and long-range events (C-001).
- **What would settle it:**
  - Kalshi against Pinnacle on moneylines directly.
  - Who moves first around injury and lineup news, with Pinnacle snapshotted far more often than three times a day.
  - What the exchanges do when Pinnacle takes a game off the board.

Polymarket pays market makers to quote near its price, and practitioners say sports quotes are copied from sharp
sportsbooks such as Pinnacle. If so, the "wisdom of the crowd" Jev was being compared with may be largely a
bookmaker's line. A **live collector** records three forecasters for every game, going forward:

| Source | What | When |
|---|---|---|
| **Pinnacle** (+ Matchbook exchange) | no-vig moneyline, via The Odds API | early in the day, 60 min and 5 min before each start |
| **Polymarket** | 1-minute price history and the result (data API since 12-23; the CLOB history API was retired) | fetched after the games, daily at 04:00 CT |
| **Jev** | blind answer: told only the league, "Away vs. Home" and the date | once per game, before it starts |

- **Experiment 9:** NHL, 2026-10-06 to 12-05 ([pre-registration](docs/PREDICTIONS-NHL.md)). The plan expected about
  400 games by its original stop date of 11-05, which overstated the schedule: 193 were usable by then. On 11-17,
  before any measure was computed, collection was extended to 12-05 (ADC-015). Final: 341 usable games.
- **Experiment 9b (running):** the NHL replication sample, 12-06 to 04-10, scored once after 04-10 and never pooled.
  Each prediction gets a verdict match and an estimate-consistency check, with no overall pass/fail (amendment
  2026-12-23). Experiment 9's saved report (`docs/reports/`) must be reproduced exactly in April.
  - **Progress, 2026-12-26 (counts only, no measures):**
    - **Games:** 40 usable so far. 63 lack Pinnacle's last pre-game snapshot, and 1 lacks a Polymarket price.
    - **Why so many are missing:** almost all were lost because the collecting Mac was off on most game evenings from
      12-06 to 12-17. Coverage was complete from 12-18 to 12-21, and the league was on its holiday break 12-23 to
      12-25.
    - **Polymarket outage:** Polymarket retired its price-history API around 12-10. The collector switched to the
      replacement on 12-23. Games from 12-06 to 12-15, whose 1-minute history had expired, use 5-minute prices; they
      are flagged in the data.
    - **Team names:** the matcher now ignores accents and periods, after Polymarket renamed two teams.
    - All of these operational changes are recorded as dated amendments in the
      [NHL plan](docs/PREDICTIONS-NHL.md).
- **Experiment 10:** MLB postseason, Division Series through the World Series, a pilot of about 20 games
  ([pre-registration](docs/PREDICTIONS-MLB.md)).
- **Experiment 12:** NCAA football, every game with an AP Top 25 team on Saturdays from 10-10 to 12-05, pooled with NHL
  and MLB for C2 and J1 ([pre-registration](docs/PREDICTIONS-NCAAF.md)).
- **Experiment 13:** NCAA football spreads and totals three days out. Every Wednesday before a Top 25 Saturday, one
  snapshot reads Pinnacle's lines, the Kalshi and Polymarket ladders (each turned into one line), and blind Jev's
  margin and total. Do the exchanges price the line like the book, and how much of a spread can a model with no
  current information reproduce? ([pre-registration](docs/PREDICTIONS-SPREADS.md))
- **Experiment 14:** every NBA game from 10-22 to 12-05, moneylines only, from free sources: Polymarket and Kalshi
  (1-minute histories fetched after the games), blind Jev before tip-off, ESPN results. No sportsbook and no Odds API
  credits. Do the two exchanges agree, and does Jev track the closing crowd less in the NBA than in college football?
  ([pre-registration](docs/PREDICTIONS-NBA.md))

Pre-registered tests:
- **Crowd or book.**
  - **C1:** do Polymarket and Pinnacle agree?
  - **C2:** does Polymarket predict anything beyond Pinnacle?
  - **C3:** when they disagree an hour before the start, which one moves toward the other?
- **What Jev agrees with.**
  - **J1:** does Jev side with the crowd or the book where they differ?
  - **J2:** is Jev closer to the early line (mostly a strength rating) than to the close (which adds game-day news)?
  - **J3, J4:** Jev trails both sources, and tracks the book more in college football, where strength gaps are wide.
- **Across sports (experiment 14).** E1-E2: do Polymarket and Kalshi agree, and does either add to the other? X6: is
  Jev's agreement with the closing crowd lower in the NBA than in college football?

Agreement alone cannot separate copying from two good forecasters reaching the same answer, so C2 and C3 are the
decisive tests. C2 came out null, as copying predicts. C3 could not be run, because the two prices never diverged
enough.

## Headline findings so far

| # | Question | Finding |
|---|---|---|
| C-001 | Does blind Jev track Polymarket on long-range markets? | Moderately: ρ 0.52 on contested markets (p = 0.002). Misses are events after its training cutoff. |
| H-001 | Where does Jev's knowledge end? | AUC against outcomes about 0.82 on 2024 markets, falling to about 0.63 in 2025 Q2 onward; the crowd stays at 0.90-0.98. No memory of surprises. |
| B-001, O-001 | Can rewording the question make Jev match the market on Braves games? | No. 220 request configurations, none matched Polymarket in every part of the season; the best was within luck. The wording changes Jev's numbers, not its accuracy. |
| T-001, T-002 | Tennis: does Jev know the players? | Where it knows them, yes: AUC 0.69 on tour-level matches (market 0.78), about 0.55 on Challenger/ITF. All question types score alike once Jev has knowledge. Jev adds nothing to the market, and its strength score flags players it doesn't know. |
| S-001 | Does the Braves-optimal wording carry over to MLB, NFL, NBA, NHL? | No. It never helps, and it significantly hurts MLB. Jev can't infer home team from "A vs. B" (Polymarket lists away first). |
| N-001 | Is the tennis result specific to Jev? | No. A free local 9B model (Nimble) matches Jev's AUC within ±0.01 and orders matches like it (ρ 0.83-0.86). |
| G-001 | Tonight's games, 27 resolved (counts only) | Nobody beat a coin flip: market Brier 0.249, Jev 0.264. |
| K-001 | Pop culture, question and options only | The crowd wins easily: Brier 0.071 against Jev's 0.190; top pick right in 11 of 12 events against Jev's 3. |
| M-001 | MLB postseason (n = 18, descriptive) | Polymarket and Pinnacle nearly identical; Jev near a coin flip. |
| L-001 | NHL (341) and college football (125): crowd or book? | The book. ρ 0.997-0.999, Polymarket adds nothing out of fold (pooled n = 484), no hour-out gap ever reached 3 points. Jev trails both (AUC 0.57-0.69 vs 0.67-0.78) and sides with neither; it tracks the book more in college football (J4). |
| L-002 | College football spreads and totals, three days out (113 games) | Kalshi and Polymarket lines within about 0.3 points of Pinnacle's and equally accurate. Jev's margins are half-size (SD 6.4 vs 12.5), miss by 4.5 more points, and reach r 0.54 with the spread (predicted ≥ 0.60: failed). No edge against the line. |
| L-003 | NBA, free sources (315 games) | Polymarket and Kalshi interchangeable (ρ 0.999). Jev AUC 0.57 vs 0.75, agreement ρ 0.30, far below college football (X6). |

**What carries across:** with only a matchup in the state, Jev expresses a **reputational prior**. The question type
and wording decide how that prior is expressed, not what it knows. The crowd's edge is current information: 2026
form, injuries, lineups. That prior agrees with the market more in college football than in the NBA and NHL, as
predicted if strength gaps that follow long-standing reputation are what Jev can see (direction confirmed, mechanism
not measured). In sports, "the crowd" Jev is
compared with is, to within a point, the bookmaker.

## Run it locally

```bash
python3 -m venv .venv && .venv/bin/pip install python-dotenv     # + torch transformers huggingface_hub for the openjev arm
printf 'AI_GATEWAY_API_KEY=...\nODDS_API_KEY=...\n' > .env        # Vercel AI Gateway key (Jev); The Odds API key (free tier)
.venv/bin/python live_odds.py --sport nhl tick            # one collection pass (run every 2 min by a LaunchAgent)
.venv/bin/python live_odds.py --sport nhl status
.venv/bin/python live_odds.py --sport nhl collect-poly    # after games: Polymarket prices and results
.venv/bin/python live_odds.py --sport ncaaf collect-scores  # after games: ESPN final scores
.venv/bin/python nba_free.py tick                         # NBA: schedule, Jev, and an hourly collect (no Odds API)
.venv/bin/python nba_free.py status
.venv/bin/python analyze_live.py counts                   # usable games so far; `report` once collection closes
.venv/bin/python analyze_nba.py counts
.venv/bin/python tennis_jev.py report                     # any finished experiment re-reports from runs/
.venv/bin/python -m unittest discover tests               # statistics and the live analyses on synthetic data
```

No Polymarket account is needed: its Gamma and data APIs are public. The CLOB price-history API used until 12-10
was retired; its replacement keeps 1-minute history for only about 7 days, so the daily collect matters. Results in `runs/` are regenerable and gitignored.
The Odds API free tier has no historical odds, so the Pinnacle comparison is collected going forward.

## Architecture

- **Transport:** `jev.py` (gateway, retries); `openjev_arm.py` (a local open 4B Jev-like model as a control).
- **Market data:**
  - `markets.py` / `history.py`: long-range markets;
  - `braves.py`, `tennis.py collect`: resolved games with pre-match prices;
  - `live_odds.py`: live Pinnacle collection;
  - `nba_free.py`: NBA schedule and results (ESPN), Polymarket and Kalshi histories, all free;
  - `ladders.py`: Kalshi and Polymarket spread and total ladders turned into one line each.
- **Experiments**, one module each:
  - `run.py` / `analyze.py`: experiments 1 and 4;
  - `braves_iter.py`: experiment 5;
  - `braves_opt.py`: experiment 6, the 220-config search;
  - `tennis_jev.py`: experiment 7;
  - `sports_jev.py`: experiment 8;
  - `live_odds.py`: experiments 9, 10, 12 and 13 (collection); `nba_free.py`: experiment 14;
  - `analyze_live.py`, `analyze_spreads.py`, `analyze_nba.py`: their analyses, committed before collection closes.
- **Method:**
  - every Jev request is fresh and stateless (no cache, no session);
  - pick cut-offs are fitted on held-out time blocks;
  - paired bootstrap CIs;
  - a shuffled-outcome null for any search.

## Practical applications

- **Judging an LLM forecaster honestly.** Agreement with a market is not skill. Score against outcomes, against a
  sharp book, and across a knowledge cutoff.
- **Prompt design for structured-output models.** Question type mattered only when the model had little to go on. An
  instruction about information the model can't see (e.g. "consider home field") made its ordering worse, not better.
- **Reading prediction markets.** In the sports measured here, a Polymarket or Kalshi game price is, to within a
  point, a sharp book's line. Treat it as the book's forecast, not as an independent crowd.

## Research directions

- **Did Jev learn bookmaker lines in pretraining?** Compare Jev with Pinnacle closing odds on soccer matches before
  and after its cutoff (free historical CSVs).
- **Does the order book carry information beyond the price?** Record depth and imbalance as well as the midpoint.
- **Framing in markets:** the partition dependence that Sonnemann et al. found, tested on Polymarket's bucketed and
  multi-outcome markets.

## Code structure

```
crowd-calibration/
  jev.py  openjev_arm.py  vendor/            model transports
  markets.py  history.py  braves.py  braves_season.py  tennis.py  games.py  resolve.py   data
  run.py  analyze.py  analyze_history.py  analyze_games.py  questions.py  game_questions.py  culture.py
  braves_iter.py  braves_opt.py  tennis_jev.py  sports_jev.py  live_odds.py  ladders.py  nba_free.py   experiments
  analyze_live.py  analyze_spreads.py  analyze_nba.py                                                    live analyses
  docs/PREDICTIONS-*.md   pre-registrations (committed before each run)
  docs/ADC.md             architecture decisions
  docs/reports/           saved reports of closed experiments (the 9b reference)
  tests/FINDINGS.md       the empirical record, including failed predictions and corrections
  tests/test_stats.py  tests/test_analyze_live.py  tests/test_analyze_spreads.py  tests/test_analyze_nba.py
  tests/test_nba_free.py
```

## Literature

- Wolfers, J. & Zitzewitz, E. (2006). *Interpreting prediction market prices as probabilities.* NBER w12200.
- Manski, C. (2006). *Interpreting the predictions of prediction markets.* Economics Letters 91(3).
- Hanson, R. (2003). *Combinatorial information market design.* Information Systems Frontiers 5(1).
- Sonnemann, U., Camerer, C., Fox, C. & Langer, T. (2013). *How psychological framing affects economic market prices
  in the lab and field.* PNAS 110(29).
- Snowberg, E. & Wolfers, J. (2010). *Explaining the favorite-longshot bias.* Journal of Political Economy 118(4).
- TypeSafe, *Jev documentation and jaggedness notes*, docs.typesafe.ai.

License: MIT.
