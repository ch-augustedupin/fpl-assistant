# CLAUDE.md

Weekly Fantasy Premier League advice for the owner's team "Vodka Juniors" (entry **3442422**) in the private H2H
league "Fantasy PL 26/27" (**620050**, 18 friends). Python, no build step. IDs and Europe teams live in `config.json`.

## Start here (any computer)
Claude Code chat history is stored per computer, so a new session starts without past conversations. Read
`notes/SEASON.md` first: the private season log (chips used, results, the owner's preferences). It is git-ignored and
syncs only through Google Drive; if it's missing (e.g. a fresh git clone), ask the owner and rebuild it from the API
(`entry/{id}/history/` has chips and points). Update it after every gameweek review.

## Commands
```bash
pip install -r requirements.txt
python fpl_report.py                              # report for the next deadline, also saved to reports/GW{n}.md
python fpl_report.py --override "Saka=50,Rice=0"  # late press-conference news (percent chance of playing)
python fpl_report.py --exclude "Haaland" --max-transfers 3 --horizon 6 --ft 2
python backtest.py --gws 3 4 5                    # model vs naive form on finished GWs
```

## Weekly routine (in a Claude Code session, ~2 days before the deadline)
1. Run the report. 2. Web-search pre-match press conferences for flagged/doubtful players in the squad and the
transfer targets. 3. Rerun with `--override` for anything newer than the FPL `news` field. 4. Summarise for the user.
The user makes transfers on the FPL site themselves — this tool never logs in.

## Data (public API, no login): `fpl/api.py`
`bootstrap-static/`, `fixtures/`, `element-summary/{id}/` (one per player, ~570 calls ≈ 2–3 min, cached in `cache/`
per finished GW), `entry/{id}/`, `/history/`, `/transfers/`, `/event/{gw}/picks/`, `leagues-h2h/{id}/standings/`,
`leagues-h2h-matches/league/{id}/?event={gw}`. Opponents' new transfers are hidden until the deadline.
- 2026/27 quirk: `teams[].strength_attack_*` / `strength_defence_*` are all 0, so team strength is computed from
  fixtures (75% xG + 25% goals, shrunk to `strength_overall_*`).
- Scoring comes from `game_config.scoring` (includes defensive contribution: DEF 10 CBIT, MID/FWD 12 CBIRT → 2 pts).
- Selling price = purchase + half the profit (floor). Purchase price from `/transfers/`, else `now_cost - cost_change_start`.

## Model (`fpl/model.py`)
- Per-90 rates (xG, xA, saves, bonus, yellows, DC hit rate) = recency-weighted this season (DECAY 0.8 per GW)
  + last season (≤ 8 games' weight) + a small position prior.
- Minutes: P(start), P(sub), minutes when starting from the last 6 GWs; × chance of playing (status/news/overrides);
  injured players recover gradually over later GWs. Europe clubs (config) get a small rotation penalty if not nailed.
- Fixture: team λ = mu × attack × opponent defence × home advantage 1.10; CS = exp(-λ_opp).
- Flags: injury news, rotation risk, often subbed, 1 yellow from a ban (4 YC by GW19, 9 by GW32), price change / net transfers.
- Backtest (GW3–5): correlation 0.41–0.45 vs 0.25–0.39 for naive form; MAE ~1.8 vs ~2.1.

## Optimiser (`fpl/optimize.py`)
PuLP integer program over the horizon (decay 0.85): transfers now, XI + captain re-picked each GW, bench weight 0.1,
≤3 per club, budget with selling prices. Plans for 0..N transfers + a wildcard plan. The report recommends the best
score = objective + 1.5 per banked FT − 3 extra per −4 hit (hits need a clear margin). Hard asserts on squad legality.
- PuLP is pinned `<4`: 4.0 changed the `LpVariable` API and ships no solver (CBC is bundled with 3.x).

## Git
Repo-scoped identity `ch-augustedupin <ch-augustedupin@users.noreply.github.com>`. PUBLIC repo https://github.com/ch-augustedupin/fpl-assistant (branch main). The user wants no league members' real names
and no transfer plans public: reports/ is git-ignored, notify.py captures the report output so Actions logs stay clean,
and the README example is made up. Keep it that way. The bot commits `state/sent.txt` — `git pull` before editing.

## Delivery (`notify.py` + `.github/workflows/weekly-report.yml`)
- Actions runs hourly (GitHub actually fires every ~2–6 h). `notify.py` phases: **main** when the deadline is 1–38 h
  away (Thursday evening Bogotá), **friday** when 1–12 h away and main already went out (Friday 17:00+ Bogotá).
  `state/sent.txt` lines `<gw> <phase>-<channel>` (bare `<gw>` = all, legacy); a failed channel retries every run.
  Friday compares with `state/GW{n}.fingerprint.json` (HMAC of each decision, key derived from RESEND_API_KEY or
  CALLMEBOT_APIKEY; rotating that secret makes one Friday report "everything changed"). The bot commits only `state/`.
- `fpl_report.py` writes `reports/GW{n}.json` (transfers, captain, vice, XI, bench, squad statuses) for the comparison.
- CallMeBot outages: HTTP 207/208 with "Service is down" (seen 8–15 Oct 2026). Only HTTP 200 + "queued" counts.
- Email: Resend API if `RESEND_API_KEY` is set (from onboarding@resend.dev to the account owner's address; Gmail
  refused SMTP logins from GitHub runners with the correct app password), else Gmail SMTP with an app password (secrets `GMAIL_USER`, `GMAIL_APP_PASSWORD`, optional `MAIL_TO`).
  Full report as HTML with the summary box on top. WhatsApp: CallMeBot (`WHATSAPP_PHONE` with country code,
  `CALLMEBOT_APIKEY`), summary only (`reports/GW{n}.summary.txt`, ~400 chars).
- Telegram: `send_telegram` (summary message + full report as a .md document), secrets TELEGRAM_BOT_TOKEN /
  TELEGRAM_CHAT_ID set by `telegram_setup.py` (token via getpass → `gh secret set`, never printed). A channel only
  takes part if its secret exists (`configured()`), so an unconfigured one doesn't retry forever.
- Chips: `fpl/chips.py` → report section + summary line ("🎯 Chip: PLAY …" / "Chip to consider"). TC/BB compare this
  week with every later GW of the chip window (same squad); FH = one-week team gain (≥12), WC = horizon gain (≥15).
  Chips to play are part of the Friday comparison (`chips` in the fingerprint).
- Chips are judged in LEAGUE POINTS (user's request: the goal is winning the H2H league): `h2h_schedule()` gets the
  opponent of every GW in the chip window (pairings are published to GW34), their predicted score (model on their
  current squad, blended 60/40 with their season average for later weeks), and a weight: 1.5× vs a direct rival
  (within `RIVAL_GAP`=3 league points), fading 0.1 per week ahead. Gain = 3 × weight × Δ win chance; later weeks are
  discounted 2.5%/week (max 25%) so the best of many noisy future weeks doesn't always win. Replays use today's
  table for rivalry, so they are only indicative.
- Only ONE chip per gameweek in FPL. Combo the user asked about: Wildcard now → Bench Boost next week (the WC
  squad's bench is ~15 xPts vs ~9); for GW8 this beat Bench Boost now by ~0.9 league points.
- Wildcard squad section in the report whenever the advisor rates WC play/consider, with one line per change
  (`wildcard_pairs` + `why_out`: out → in, xPts gain, money, short reason each way). The user does NOT want a keep
  list in config; `--keep "Name"` exists only for one-off local runs (keeping Rogers in the GW8 WC cost 1.3 xPts).
- If fpl_report.py crashes, notify.py sends a one-line alert (Telegram + email) once per GW (`<gw> alert` in sent.txt).
  GW8 lesson: a Wildcard loop reused `o` (the H2H opponent) and every run crashed for 16 h. After ANY edit to
  fpl_report.py, run the whole script and check its exit code — don't only grep the section you changed.
- Test: `python notify.py --force --dry-run` locally, or Actions → "Run workflow" with force.

## Lessons from GW6 (lost 49–54; fixes in `fpl/model.py` and `fpl_report.py`)
- João Pedro was benched on a 24-day-old "75%" flag and scored 12: doubtful flags older than `STALE_DAYS` now fade,
  and 0-minute games after injury news are absences, not rotation (they were penalised twice).
- Szoboszlai's injury surfaced on matchday, after the deadline: not predictable. Bench order is the only protection.
- Captain: Fernandes (6.2 xPts) over Haaland (5.5) while the opponent captained Haaland. When favoured, the report now
  copies the opponent's last captain unless ours is more than `CAPTAIN_MATCH_GAP` better.
- The Thursday report goes out before Friday press conferences, so the user asked for the Friday update (phase friday).
