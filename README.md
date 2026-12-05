# bonzy-almanac-static

Game images for [The Bonzy Almanac](https://bonsai0t.github.io/bonzy-almanac/), served by GitHub Pages at
https://bonsai0t.github.io/bonzy-almanac-static/. The site builds every image address from this one base.

**These images are not covered by the site's MIT license.** They come from Project Zomboid, © The Indie Stone,
and are used under The Indie Stone's terms for fan content: https://projectzomboid.com/blog/support/terms-conditions/

Thanks to The Indie Stone for creating Project Zomboid (https://projectzomboid.com/), which made this possible. This is an unofficial fan production for non-commercial purposes made under the [Indie Stone Terms](https://projectzomboid.com/blog/support/terms-conditions/)

## Layout

| Path | What |
|---|---|
| `map/tiles/<game_build>/<level>/tile<x>x<y>.png` | The game's map, 256 px tiles. Level 0 is one pixel per square; each level up halves that. A tile at level L, index x, y covers squares x·256·2^L to (x+1)·256·2^L. |
| `icons/<game_build>/<texture>.png` | Item icons, cut from the game's texture packs by `parser/icons.py` in the site repo, at their full frame size (32 px) |
| `traps/photos/<game_build>/<x>_<y>_<z>.jpg` | (planned) an in-game photo of each pre-placed trap's spot |

Tiles are copied from the lab dashboard by `tools/map-fetch.mjs` and icons cut by `parser/icons.py`, both in the site repo. Nothing here is built; it is served as is.
