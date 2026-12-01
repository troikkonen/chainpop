# Chain Pop

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

One tap sets off a chain reaction of glowing neon bubbles. Hold to aim (the dashed ring shows your blast), let go to pop.
Every bubble a blast touches pops with a blast of its own. Pop enough for a star; three stars is close to the perfect tap.

- index.html: the whole game in one file (for a website). artifact.html: the same page without the html/head/body skeleton, for a claude.ai artifact.
- Build: `python3 tools/build.py` (src/page.tpl.html with /*CORE*/ = src/core.js wrapped in its own scope, /*LEVELS*/ = src/levels.js, /*SOUND*/ = src/sound.inc).
- Bubbles (src/core.js KINDS), each with its own symbol so they read by shape, not colour: Bubble (plain), Nova (star, huge blast),
  Zap (bolt, lightning to the two nearest bubbles), Shell (hexagon, needs two different blasts), Vortex (spiral, pulls bubbles in),
  Cluster (five dots, four sparks fly out and pop again). New kinds arrive at levels 4, 7, 11, 15 and 19, each with a short intro card.
- Same board, same chain on every phone: the simulation uses only + - * / and Math.sqrt (no trig) at a fixed 60 steps a second,
  and bubbles pass through each other, so the daily puzzle and challenge links really are the same game for everyone.
- Levels: 30 (LEVEL_SPECS in core.js). tools/levels.js picks each level's seed, finds the best tap with the solver
  (tries taps on and between bubbles every 12 steps for 8 s, then polishes) and sets the stars:
  1 star = what a tap on a random bubble reaches about half the time early on, rising later (with a floor of 40 to 65% of the best);
  3 stars = the best tap less a little slack; 2 stars halfway. It writes src/levels.js (takes about 10 minutes on 4 cores for 400 days).
- Daily Pop: day 1 is 1 Dec 2026 (local date). dailySpec(day) makes the board; DAILY in levels.js has its best tap and stars for days 1 to 400
  (after that the stars fall back to 35/55/75% of the bubbles). 3 tries a day, best counts; the streak counts days in a row with a try.
  Share result gives a text with stars and a dot bar.
- Challenge a friend: `#vs=NAME~POPS~L12` (a level) or `~D3` (a daily board). Opening it deals the same board and compares chains.
  A friend's daily link doesn't use up your tries. No server, so a link can be edited by hand. SITE in the template is https://chainpop.stooplight.com/ (not set up yet).
- Sound: same engine as Gravsling, Stack Attack and Spacejong (rendered once at load, unlocked by the first tap, silenced when the page is hidden).
  Pops climb a pentatonic scale as the chain grows; three stars or a perfect tap plays the Stack Attack fanfare. New music loop (Am F C G at 96 bpm).
- Settings: sound effects, music, screen shake, your name. Progress in localStorage keys chainpop.*.
- `#auto=L5` or `#auto=D` plays the best tap by itself (for recording clips).
- Checks (need jsdom, @napi-rs/canvas and node-web-audio-api@1.0.9 installed somewhere): tools/render.js OUT NODE_MODULES plays levels 1, 4 and 30 and the daily
  in jsdom with real canvases and saves frames; tools/vstest.js NODE_MODULES plays a challenge link; tools/soundtest.js NODE_MODULES renders every sound.

## License

MIT, see [LICENSE](LICENSE). All graphics and sounds are drawn and synthesised in code.
