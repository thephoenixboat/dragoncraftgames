# DragonCraft Games

[www.dragoncraftgames.com](https://www.dragoncraftgames.com)

GitHub Pages publishes this site from the root of `main`. The homepage and the original
`dragonia.html` bookmark both show the full game catalogue. Keep the two pages in sync.

- [Alpyland](https://www.dragoncraftgames.com/alpyland.html) has the snow forecast, Tignes lift map, Skitrain and Großarl guides.
- [Scienceville](https://www.dragoncraftgames.com/scienceville.html) has the world data explorer, mineral simulation and astronomy gallery.

### Games

| Group | Page | Games |
|---|---|---|
| Adventure | `adventure-games.html` | Jamie v Zombie Ross, Alien Invasion, Dragon Egg Island, Dragon's Lair |
| Arcade | `arcade-games.html` | Poo Catcher, Dragon Blocks |
| Quiz | `quiz-games.html` | World Cup 2026, Guess the Flag, Capital Cities, Wild Facts, The Boys' Quiz, S&P 500 Guesser, Times Tables |
| Bible | `bible-games.html` | Jonah and the Whale, David and Goliath, Daniel and the Lions' Den, The Birth of Jesus, Feeding the 5,000, Noah's Ark, Moses and the Red Sea, The Good Samaritan, Grow Your Church (`churchgrowth/`) |

Each game is a single self-contained HTML file in the root folder, except Grow Your Church, which has its own folder.

### Other pages

These still work at their own addresses but no menu links to them: `dashboard.html`
(UK electricity statistics, built from `data/` by `scripts/`) and `RR Engines/` (aero engine
dashboard; see its own README).

## How it fits together

- **Shared header:** every page under the home page starts with the same `dc-bar` block, styled by `brand.css`: the green
  dragon logo and DragonCraft Games (always links to `index.html`), then the section menu. Phones show only the page's
  own section, marked with `aria-current`. Copy the block from a page in the same section when you add a game. It hides
  during play in Dragon Egg Island, Poo Catcher and (on small screens) Dragon Blocks.
- **Look and feel:** `dragoncraft.css` styles the catalogue and section pages. `realm.css` gives the
  games and tools the same navy, lime and white look plus their own artwork, and `dragonia-bible.css` styles the Bible adventures.
  The artwork is in the `*.webp` files. When you change a shared stylesheet, bump its `?v=` value in the pages that load it so browsers fetch
  the new copy.
- **Missing pages:** `404.html` sends visitors back to the games.
- **Saving progress:** browser saves are specific to each domain. Local scores from the former domain stay there.
- **Poo Catcher high scores:** a player who wants to publish a score is taken to GitHub to add a small file under
  `_data/poo_scores/`. When it's merged, GitHub Pages (Jekyll) builds the shared table at
  `poo-catcher-scores.json`.
- **Outside data:** the snow forecast reads public weather services (Open-Meteo, GeoSphere Austria, French open data
  from data.gouv.fr) live in the browser.

## Tests

Open `tests/index.html` in a browser to run the test suites for Alien Invasion, The Boys' Quiz, Dragon Blocks,
Dragon Egg Island, the snow tracker, Times Tables and Jamie v Zombie Ross. `scripts/sync-dragon-egg-tests.js`
keeps Dragon Egg Island's tested logic in step with the game.

## Folders

| Folder | Contents |
|---|---|
| `alpyland/` | Skitrain and Großarl guides, with their maps and offline support |
| `dfpt-engine/` | Built Inside MgSiO₃ site, with its TypeScript source in `src/` (see its README) |
| `evans-astrophysics/` | Evan's Astropage |
| `docs/dragon-egg-island/` | Design brief and notes for each round of Dragon Egg Island |
| `data/`, `scripts/` | Electricity data and the Python scripts that build it, plus the snow-history builder |
| `tests/` | In-browser test runner and suites |

## Sister site

The Aqueduct of Troas and the other Project Value games live in
[thephoenixboat/project-value](https://github.com/thephoenixboat/project-value), at
[aqueduct.dragoncraftgames.com](https://aqueduct.dragoncraftgames.com).
