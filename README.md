# Sunday 6 December 2026 — The World in One Day (32 dated stories, 13 drawn scenes, map + date check): Fort Hood firing squad, Fujian tunnel fire, Reko Diq attack

[![news-image-20261206](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/aahcoba8-maker/makefun-news-image-20261206/rank.svg)](https://make.fun/bounty/news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/aahcoba8-maker/makefun-news-image-20261206/reward.svg)](https://make.fun/bounty/news-image-20261206)

A one-page newspaper that sums up the world's news of Sunday 6 December 2026 in a
single 1024×1024 PNG: a masthead with the date and a date check, one lead story,
8 featured cards, a world map with 30 numbered pins, and an IN BRIEF strip —
32 dated and sourced stories across 6 continents, 13 hand-drawn scenes.

## Run it

```sh
node main.ts
```

Node 22+, standard library only — no dependencies, no network, no system fonts.
The program writes `entry.png` to `$MAKEFUN_OUTPUT_DIR` (or to `output/` next to
the script when the variable is not set). It is fully deterministic: two runs
write byte-identical files. If rendering ever fails, it falls back to the
`entry.png` shipped in this repository and validates it before writing.

## What is on the page

- **Lead:** Fort Hood firing squad — ex-Army Maj. Nidal Hasan executed Saturday
  by a 14-soldier firing squad; the first US military execution since 1961
  (AP / US Army, 6 Dec 2026).
- **Featured (8 cards, each with its own drawn scene):** China tunnel fire kills
  26 (CCTV / Xinhua), Reko Diq mine attack (AP / ARY News), US F-16 down near
  Hormuz (US CENTCOM / AP), Saudi coalition vs Houthis (AP), 600,000+ Russian
  troops killed (UK / Reuters), Trump picks Waltz as press secretary (AP),
  Putin unlikely at G20 Florida (AP), Gaza peacekeepers approved
  (AP / Israel MFA).
- **World map:** 30 numbered pins, one per story with a land location (stories
  23 and 28 have no single land location and carry no pin), plus 4 spot scenes
  in the open ocean — a ship, the UN building, a chess board, a trophy.
- **IN BRIEF:** the remaining 23 stories, one line each with source and date,
  from Congo violence to the Man United bus protest.

Every story on the page names its source and the date 6 December 2026.
The PNG encoder and the 8×8 bitmap font are written from scratch in this
repository (`main.ts`, `font.ts`); the image is drawn entirely from pixel
primitives — lines, boxes, circles, polygons — with no external assets.
