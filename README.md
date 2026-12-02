# Tiny Checkers Engine

![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/fhldall/tiny-checkers-agent/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/fhldall/tiny-checkers-agent/reward.svg)

Entry for the [tiny-checkers bounty on make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg). Single-file, deterministic Python 3.13 OpenSpiel 8x8 checkers engine, stdlib only (`http.client`, `json`, `os`, `lzma`).

## Engine Design
- **Board & Movegen:** 36-bit bitboards with 4 guard bits; compulsory captures, multi-jump DFS (incl. king loops), crowning ends move, 40-ply no-capture draw checked before lack of moves, 400-ply cap where a locked side still loses.
- **Search:** ID negamax (depths 1-44), aspiration (`+/-40` cp from depth 4), PVS, per-move TT (exact/lower/upper bounds, mate-distance normalization, best move, full NC `0..39`, exact cap distance `400-t`), forced-capture QS, single-reply extensions (`y<48`), LMR (1-2 plies on late quiet moves), TT/promotion/killer/history/center-8/capture ordering.
- **Eval & Texel:** 12-bit lookup tables (man 200, king 310, mirrored man PST, symmetric king PST) with exact full leaf eval (no lazy eval). Texel weights confirmed on 60 held-out pairs vs pre-Texel: combined `+6.25 pp` (95% CI `[+0.42,+12.08]`). Includes back-rank, dog-hole, mobility, phalanx, trapped/cornered kings, crown threats, runaway cones, endgame opposition/mop-up/distance, draw contempt (`-14`/`+18`), 40-ply scaling from ply 12.
- **Bank & Transport:** `12M`-node trial bank with carry and deterministic level weights (`lv<=4:0.40, 5:0.70, 6:0.90, 7:1.15, >=8:1.30`, `<=950k`/game; clock-independent). Phase taper `bk//(24 if pcs>=19 else 16 if >=10 else 13)`, `55k` move cap, `0`-spend on single legal move or `bk<2`. HTTP/1.1 keep-alive with safe `/game` reconciliation on ambiguous `/move` failures: never blindly resends `/move`; resends once only if same game & ply, adopts progressed history, carries between-game/`done` with single bank settlement, bounded at 3 reconciliations/move.

## Verification
- **Correctness & Parity:** `10,000` positions (`44,849` transitions, `0` diffs), terminal precedence (`NC 39/40 x ply 399/400`), warm/cold TT probes (`NC 0..39`, cap `318..399`), no lazy eval, strict accounting, 60-pos corpus parity (`0/60` diffs), lost-ack reconciliation suite (readable & packed).
- **24g 1-CPU Mock:** `4W/16D/4L` (~1369 Elo); normal `127.33s` (`<=300s`), worst game `7.30s`, worst move `0.326s`; stressed replay `127.67s`, `1,382/1,382` exact.
- **Official local grade:** 1386 Elo mean over 3 trials (1415/1440/1304), 0 timeouts, replay exact.

## Byte Sizes
- `main.py`: 4,076 bytes (limit: 4,096)
- `LICENSE`: 1,094 bytes
- Repo total (4 files): 8,077 bytes (limit: 8,192)
