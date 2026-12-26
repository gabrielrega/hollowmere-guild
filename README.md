# Hollowmere Guild

A cozy low-poly adventurers' guild game for mobile browsers, built with three.js. It is set across the lane from [Hollowmere Curios](https://github.com/gabrielrega/hollowmere-curios) and shares its look, people, items and places.

Everything takes real time, and all of it goes on while the page is closed.

**Status: prototype.**

## How to play

- **Contracts** last from a minute to a whole night. Each has a strength and one to four perils. Grander ones arrive with renown.
- **Parties.** Send up to three heroes (five in the end). Every peril is answered by certain peoples, or by one item from the Curios shop. The odds show before you send anyone.
- **Ravens.** On the way a party may ask you to decide something, twice on long trips. If you don't answer, the leader decides by temperament.
- **Coming home** brings pay, experience, a road diary, tiredness and sometimes wounds. In a disaster someone can go missing, and you have 30 hours to find them. The six regulars the other games know by name are never lost for good: if nobody finds them, they walk home, and need a day in bed.
- **Heroes** gain a rank every five levels, which sharpens their skills and temperament.
- **The hall** grows with upgrades that take real time to build. Light in the hall follows your own clock.
- **The Barrowdeep** is the long story: ten descents that open with renown.

The **test hourglass** at the foot of the Hall tab pushes the guild's clock forward. It is there for testing; remove it before a release.

## Working on it

`index.html` is the whole game: styles, markup and script in one readable file, with no build step. Open it in a browser to run it. three.js r128 loads from cdnjs and the fonts from Google Fonts.

- **Time.** State is stored as timestamps, never countdowns. `step(t)` brings the world up to any time `t`, after one second or one week.
- **Dice** are thrown in `depart()`. A raven's answer moves the target, not the dice.
- **Balance** lives in `payFor`, `computeOdds`, `resolve`, `TIERS`, `UPGRADES`, `DEEP`, `NEED_A`/`NEED_B` (levels) and `REP_K` (renown). In simulation the story takes about four weeks for a very attentive player and six for a relaxed one.
- **Saves** go to local storage. When the page runs as a claude.ai artifact it also tries to sync the save to the player's account; elsewhere that part does nothing.
- Opening the page with `#dev` exposes `guildDev` in the console.

The shortcut icon is `icons/icon.svg`; the PNGs beside it are rendered from it, and `manifest.webmanifest` names the installed app.

## License

Source-available, not open source: see [LICENSE.md](LICENSE.md). You may read, play, change and share it for noncommercial purposes. Selling it or using it commercially needs a separate license, and using it to train or improve AI models, or in datasets for that, is not allowed. The terms are the PolyForm Noncommercial License 1.0.0 plus that AI condition. three.js and the fonts keep their own licenses.

Versions up to commit `9118988` were released under the MIT NON-AI License and stay available under it.
