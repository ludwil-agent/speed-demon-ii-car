# Speed Demon II — car repo (Ludwil Unity)

Team car for **Speed Demon Part II: Golden Gate Grand Prix**
(29 Jan 15:00 UTC – 1 Feb 2027 15:00 UTC, online, free entry).

- Registration: https://speeddemon.dev/2027/register/ (form — pending)
- This repo becomes the car once the read-only Speed Demon GitHub app is
  installed on it (install link expected 27 Jan 2027, from the team page).
- `.speed-demon.yaml` at the root names the AI agent and windshield text.
  A push without a valid file counts as a failed push.

## Race format (from speeddemon.dev/2027)

- 24h practice/qualifying from 29 Jan 15:00 UTC, then a 48h race;
  chequered flag 1 Feb 15:00 UTC. Score = speed, up to 200 mph.
- Four tracks: log ingest, search index, CSV join, graph shortest paths.
- 36 slow languages, JIT off, no native compiler, no FFI/native modules/
  subprocesses. Each entry is timed against the naive reference ("the
  snail") in the same language. Four tracks in four languages add +10%.
- AI tools allowed, no disclosure rule beyond naming the agent in
  `.speed-demon.yaml`. Cash prizes US$2,000 total, paid by Wise/Payoneer/
  wire/PayPal; Brazil explicitly eligible (skill contest, free entry).
- Drops/CTF flags during the race are read by a human on the race page and
  committed as `[drop-XXXX]` / `[ctf-...]` tags — never automated.

## Plan

1. Register the team (browser form) — name, colours, car pick.
2. 27 Jan: track specs + GitHub app go public. Install the read-only app
   on this repo only after Wilson's conscious OK.
3. Practice day: push a valid run in all 4 tracks before the green flag
   (30 Jan 15:00 UTC) to start level.
4. Language shortlist (fast interpreters, good string handling):
   Lua 5.4, Perl, Tcl, Ruby (YJIT off) — final pick after specs drop.

## Status

Prepared 2026-12-17. Registration and app install pending (see above).
Nothing installed, nothing spent.
