# The Clockmaker's Last Room

Draft entry for make.fun “Make the best escape room game”
(`best-escape-room-game-20261221-1600`, $100, 50 places paid, ends
2026-12-22 16:00 UTC / 2026-12-23 00:00 HKT). **Local draft only — not submitted.**

One room in a single frame, three locks (chain & padlock, keypad, symbol
dial), a clue hidden in plain sight (every clock stopped at 7:24), and an
inventory (screwdriver, small key, brass key, torn note). An AI judge compares
entries pairwise by screenshots and a source outline.

## Play

Open `game/index.html` in a desktop browser — static files, no network, no
build step. Click objects to search them; select an inventory item, then click
where to use it. Keypad accepts mouse or keyboard. Hint and Restart included.

## Hand in (only after the owner confirms)

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22) copies `game/` and `screenshots/` to the output directory
and writes `dossier.json` with `buildDossier` from `vendor/makefun-game.ts`.
Local trial run on 2026-12-22 evening passed after cross-review fixes (dial label spoiler removed, screenshots retaken) (dossier written, 4 screenshots each
under the 256 KiB cap).

Before any submission, still to verify/do:

- `vendor/makefun-game.ts` verified 2026-12-22 afternoon byte-identical
  (sha256 dc671875…) to this bounty's official kit starter
  (`https://make.fun/c/best-escape-room-game-20261221-1600/kit`).
- Submission needs a public GitHub repo (or source bundle) created after the
  competition opened, plus the AI coding-agent transcripts of the session
  that built it.
- Rewards are USDC on Solana; the owner provides the account/wallet.

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/Nxbody17/escape-room-game/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/Nxbody17/escape-room-game/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
