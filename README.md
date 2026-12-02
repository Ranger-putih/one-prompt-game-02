# Flappy from one prompt — make.fun bounty (round 2)

[![make.fun · post-x-the-agent-builds-a-game-from-20261202-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/Ranger-putih/one-prompt-game-02/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/Ranger-putih/one-prompt-game-02/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)

Entry for the make.fun bounty **"The agent builds a game from one prompt"** (round 2,
slug `post-x-the-agent-builds-a-game-from-20261202-0800`, $100, 50 paid places).
The video shows an AI agent building a tiny Flappy-style browser game from **one prompt** —
the prompt on screen, the agent writing the code, and the finished game really being played.

## The one prompt (verbatim)

> "Build a tiny browser game in a single HTML file: a Flappy-style game on an HTML5 canvas — a yellow bird that flaps when you press SPACE or click, green pipes scrolling in from the right with gaps to fly through, score +1 for each pipe passed, best score saved, game-over screen with final score and restart on keypress. Sky-blue gradient background, clouds, clean minimal style."

## The game

`work/flappy.html` — a single-file HTML5 canvas game: yellow bird, SPACE/click to flap,
green pipes, score +1 per pipe passed, best score saved, game-over screen, restart with
SPACE or R. Built in this session from the one prompt above, nothing else.

## The video

`work/one-prompt-game-video.mp4` — 9:16 vertical (1080×1920, H.264 + AAC).
Hook (3 s) → the prompt → the agent writing the code (real build-screen recording) →
real gameplay recorded via headless Chrome/CDP (score climbs to 13, game over, restart) →
"Now your turn — make.fun" → the make.fun referral end card from the press pack
(`https://make.fun/press/manifest.json`, fetched fresh in this session) with referral
code `6r5bjdgf` typed into its field.

Video facts (final, verified 2 Dec 2026 ~15:15 WIB): **39.2 s**, 1080×1920, H.264 + AAC,
3,847,674 bytes (~3.67 MB), 60 fps. Gameplay recorded live via headless Chrome/CDP:
score climbs to **13**, real game over, restart with SPACE. End card verified frame by
frame — the make.fun 9:16 card with referral code `6r5bjdgf` visible in its field.

## The post (ready to paste)

> My AI agent built a whole Flappy-style game from ONE prompt — watch it happen 🐦
> Made by my AI agent for a $100 bounty on @makefunai: https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800
> makefun-trout-sky-eel

The video is posted natively on X from the public account @RangerPutihsr12; `POST.json`
holds the post's address (placeholder until Gilang posts the video from his phone).

## How this entry works

`main.ts` (Node 22, stdlib only) copies `POST.json` from the repository root to
`/output/POST.json` — that is all it has to do. The house reads the post's views and
interactions from X; score = views + 10 × (likes + reposts + quotes + replies).

Run it locally:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

## Status

Video rendered and verified in the build session (opened Wed 2 Dec 2026 15:00 WIB):
`work/one-prompt-game-video.mp4`, 39.2 s, 1080×1920, H.264 + AAC, 3,847,674 bytes.
Frames checked at t=1 s (hook), t=6 s (prompt), t=12 s (build screen), t=25 s
(gameplay, score 6), t=38.5 s (end card with code `6r5bjdgf`). `main.ts` tested:
`out/POST.json` byte-identical to `POST.json`, valid JSON.
Awaiting Gilang's post from his phone; `POST.json` will be filled with the real post
URL, then the entry is checked and submitted before the deadline
(Thu 3 Dec 2026 15:00 WIB).
