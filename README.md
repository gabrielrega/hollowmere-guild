# Hollowmere Guild

A cozy low-poly adventurers' guild game for mobile browsers, built with three.js. It is set across the lane from [Hollowmere Curios](https://github.com/gabrielrega/hollowmere-curios) and shares its look, people, items and places.

Everything takes real time, and all of it goes on while the page is closed.

**Status: prototype.**

## How to play

- **Contracts** last from a minute to a whole night. Each has a strength and one to four perils. Grander ones arrive with renown.
- **Parties.** Send up to three heroes (five in the end). Every peril is answered by certain peoples, or by one item from the Curios shop. The odds show before you send anyone.
- **Ravens.** On the way a party may ask you to decide something, twice on long trips. If you don't answer, the leader decides by temperament.
- **Coming home** brings pay, experience, a road diary, tiredness and sometimes wounds. In a disaster someone can go missing, and you have 30 hours to find them.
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

## License

[MIT NON-AI License](LICENSE): use, change and share it freely, including commercially, but not for training or improving machine learning models or in any dataset made for that. Because of that restriction it is source-available rather than open source as the OSI defines it. three.js and the fonts keep their own licenses.
