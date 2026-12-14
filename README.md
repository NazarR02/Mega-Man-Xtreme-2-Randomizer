# Mega Man Xtreme 2 Randomizer

A browser based, seed driven randomizer for **Mega Man Xtreme 2** on Game Boy Color. Build a new run with shuffled rewards and progression, then play it on an emulator or compatible hardware.

## Features

- Reproducible seeds and shareable randomizer settings.
- Logic aware placement for Hearts, Sub Tanks, armor upgrades, boss weapons, shop parts, and progression keys.
- Optional boss weakness shuffle and full progression goal.
- Starting gear presets, including a custom selection.
- Fast mode, item name messages, and an option to skip the intro stage.
- X, Zero, and weapon palette customization.
- Export a complete IPS patch, a patched GBC ROM, or a BPS patch.
- Optional spoiler log and a BizHawk tracker for acquired items.

## Play

1. Obtain a clean **Mega Man Xtreme 2 (USA, Europe)** GBC ROM. The project does not include the game ROM.
2. Open [`web/index.html`](web/index.html) in a modern browser. The randomizer runs locally in the browser; an internet connection is not needed after the project files are available.
3. Choose a seed or generate a random one, set the options, and download an IPS patch. To export a patched GBC ROM or BPS patch, first select your clean ROM in the page.
4. Apply the patch to a clean ROM if needed, then start a **new game in Xtreme mode**.

Each seed and option set produces the same placements, so you can share the seed and settings with other players. Keep one complete patch per ROM; do not apply multiple complete IPS patches to the same file.

## BizHawk tracker

Open the tracker from the randomizer page and load [`web/bizhawk/mx2-tracker.lua`](web/bizhawk/mx2-tracker.lua) in BizHawk's Lua Console. Keep the tracker page, Lua script, assets, and `state.js` together. The script reads the running game and updates the tracker with acquired equipment and keys.

## Repository layout

| Path | Contents |
| --- | --- |
| [`web/`](web/) | Standalone randomizer page, tracker, and downloadable seed patches |
| [`src/`](src/) | Page template, styles, randomizer and tracker source |
| [`tools/`](tools/) | Seed generation, packaging, and development utilities |
| [`data/`](data/) | Universal item table and seed data |
| [`docs/`](docs/) | Technical notes, project context, and history |



## License

See [`LICENSE`](LICENSE).
