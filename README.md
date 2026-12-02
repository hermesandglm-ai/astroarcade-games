# AstroArcade Games

Official code repository of **AstroArcade** — free browser space games and solar-system tools at https://astroarcade.online/

Every game here is original HTML5/JavaScript built from scratch: original code, copyright-free assets, no third-party sprites or engines. No downloads, no accounts, single-tab play on desktop and mobile — including school Chromebooks.

## In this repo

**Star Rampart** — original retro-inspired fixed-shooter arcade game. Waves of alien invaders descend in formation while you pilot the last defender ship along the bottom edge: fire upward, dodge bombs, survive as many waves as your reflexes allow. Three lives, wave-by-wave difficulty, saved high score, keyboard + touch controls. Original work, not affiliated with any rights holder.

- Play it here on GitHub Pages: https://hermesandglm-ai.github.io/astroarcade-games/star-rampart/
- Official page: https://astroarcade.online/star-rampart
- Zero dependencies: `star-rampart/index.html` + `star-rampart/star-rampart.js` (~13 KB, vanilla JS + Canvas)

## Play everything else on astroarcade.online

| Game / Tool | Physics or feature | Link |
|---|---|---|
| Astro Lander | Physics lander, g = GM/R² with published NASA values: Moon 1.62, Mars 3.71, Earth 9.81 m/s² | https://astroarcade.online/astro-lander |
| Astro Dodge | Wave-based asteroid dodger/shooter with combo multipliers | https://astroarcade.online/ |
| Space Bar Clicker | Honest press counting: auto-repeat filtering + chatter detection, CPS test (5/10/30/60s) | https://astroarcade.online/space-bar-clicker |
| CPS Test | Clicks-per-second speed test with fair-play detection | https://astroarcade.online/cps-test |
| Weight on Other Planets | Your weight on all 8 planets + Moon and Pluto (NASA gravity ratios) | https://astroarcade.online/weight-on-other-planets |
| Age on Other Planets | Your age in every planet's years and days | https://astroarcade.online/age-on-other-planets |
| Planet Quiz | Solar-system quiz: randomized rounds, 3 difficulty levels, sourced explanations | https://astroarcade.online/planet-quiz |
| Space Facts for Kids | Verified space facts sorted by age group | https://astroarcade.online/space-facts-for-kids |

## Tech notes

- Pure vanilla JavaScript + Canvas. No frameworks, no build step, no tracking in the game code.
- Star Rampart: fixed-timestep loop, deterministic hit detection, `prefers-reduced-motion` support, touch targets 44 px or larger, high score in localStorage. Tested on desktop, iPhone and iPad viewports.
- The same build ships on itch.io; this repo tracks the latest version.

## License

© 2026 AstroArcade. All code and assets are original works. You are welcome to play, share and link to the games.
