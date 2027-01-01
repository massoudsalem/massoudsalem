# Asset sources and attribution

## Pokémon sprites

All seven sprites were downloaded locally from Pokémon Database's sprite CDN and were verified against the corresponding species gallery page. The gallery's `Ruby & Sapphire` entry listed each exact PNG and species alt text. The pages' footer states that Pokémon images and names are © Nintendo/Game Freak; the sprite pages do not name an individual pixel artist. No separate asset licence was stated on the pages when checked on 2027-01-01. The sprites are included here for this personal profile README, with attribution; they are not hotlinked by the README or SVG.

| Local file | Species / Pokédex no. | Gallery page | Downloaded sprite |
| --- | --- | --- | --- |
| `assets/venusaur-ruby-sapphire.png` | Venusaur #0003 | [Sprites](https://pokemondb.net/sprites/venusaur) | [Ruby & Sapphire PNG](https://img.pokemondb.net/sprites/ruby-sapphire/normal/venusaur.png) |
| `assets/charmander-ruby-sapphire.png` | Charmander #0004 | [Sprites](https://pokemondb.net/sprites/charmander) | [Ruby & Sapphire PNG](https://img.pokemondb.net/sprites/ruby-sapphire/normal/charmander.png) |
| `assets/charmeleon-ruby-sapphire.png` | Charmeleon #0005 | [Sprites](https://pokemondb.net/sprites/charmeleon) | [Ruby & Sapphire PNG](https://img.pokemondb.net/sprites/ruby-sapphire/normal/charmeleon.png) |
| `assets/charizard-ruby-sapphire.png` | Charizard #0006 | [Sprites](https://pokemondb.net/sprites/charizard) | [Ruby & Sapphire PNG](https://img.pokemondb.net/sprites/ruby-sapphire/normal/charizard.png) |
| `assets/squirtle-ruby-sapphire.png` | Squirtle #0007 | [Sprites](https://pokemondb.net/sprites/squirtle) | [Ruby & Sapphire PNG](https://img.pokemondb.net/sprites/ruby-sapphire/normal/squirtle.png) |
| `assets/wartortle-ruby-sapphire.png` | Wartortle #0008 | [Sprites](https://pokemondb.net/sprites/wartortle) | [Ruby & Sapphire PNG](https://img.pokemondb.net/sprites/ruby-sapphire/normal/wartortle.png) |
| `assets/pikachu-ruby-sapphire.png` | Pikachu | [Sprites](https://pokemondb.net/sprites/pikachu) | [Ruby & Sapphire PNG](https://img.pokemondb.net/sprites/ruby-sapphire/normal/pikachu.png) |

Each downloaded file is a 64×64 RGBA PNG with transparent pixels and a limited 12–16 color palette. The files were opened and visually checked as a contact sheet before any scene or README was composed. The SVG embeds the local copies and uses pixelated rendering rather than a smooth enlargement.

## Visual reference

[Pokémon pixel-art inspiration board](https://www.pinterest.com/rocketzer0/pok%C3%A9mon-pixel-art/) was checked as a visual reference only; no image was downloaded from Pinterest. Original SVG shapes are combined with the Kenney Tiny Town tiles listed below for the connected map.

## Kenney map tiles

The pixel-map set is [Tiny Town](https://kenney.nl/assets/tiny-town), selected from [Kenney's pixel-tagged assets](https://kenney.nl/assets/tag:pixel). The asset page identifies Kenney as the creator, lists RPG/overworld/map/pixel tags, and states that the 130-asset package is CC0. The downloaded pack's `License.txt` independently identifies Kenney as creator/distributor and [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/); attribution is not required by that license, but is included here.

- Downloaded candidate pack: `assets/kenney-tiny-town.zip` (182,243 bytes).
- Inspected local extraction: `assets/kenney-tiny-town/`; `Tilesheet.txt` specifies 16×16 tiles with 1px spacing in a 12×11 atlas. The actual atlas is 203×186 RGBA.
- `Preview.png`, `Sample.png`, the atlas, and its individual tiles were opened and visually inspected before map artwork changes. Tree stacks and house/castle compositions were test-rendered from local tiles and fitted against `Sample.png` before use: the Sample house is a 4×3 grid (`tile_0048`, `tile_0051`, `tile_0049`, `tile_0050` / `tile_0060`, `tile_0061`, `tile_0063`, `tile_0062` / `tile_0072`, `tile_0084`, `tile_0085`, `tile_0075`), and the Sample castle is a 6×5 grid (towers `tile_0102` + `tile_0126`, windows `tile_0103` + `tile_0102`, band `tile_0121`, walls `tile_0126`, arch `tile_0111`–`tile_0114` with `tile_0025` dirt behind, wings `tile_0096`/`tile_0098`, `tile_0120`/`tile_0122`, `tile_0076`/`tile_0079`). The SVG embeds these selected local tiles: `tile_0001.png` (grass pattern), `tile_0002.png` (flowers), `tile_0003.png` + `tile_0015.png` (autumn tree), `tile_0004.png` + `tile_0016.png` (pine tree), `tile_0017.png` (bush), `tile_0029.png` (mushrooms), `tile_0025.png` (castle gate dirt), `tile_0043.png` (stone path track), `tile_0048.png`–`tile_0051.png` + `tile_0060.png`–`tile_0063.png` (Dev District blue roof, dormer and gable), `tile_0052.png`–`tile_0055.png` + `tile_0064.png`–`tile_0067.png` (Pixel Town red roof, dormer and gable), `tile_0072.png`, `tile_0073.png`, `tile_0075.png` (wood walls / dock), `tile_0076.png` + `tile_0079.png` (stone wall edges), `tile_0080.png` + `tile_0081.png` (fence), `tile_0083.png` (signpost), `tile_0084.png` + `tile_0088.png` (windows), `tile_0085.png` + `tile_0089.png` (doors), `tile_0096.png` + `tile_0098.png` (castle wing battlements), `tile_0102.png` + `tile_0103.png` (castle tower top and windows), `tile_0111.png` + `tile_0112.png` (castle arch crown with portcullis bars), `tile_0123.png` + `tile_0124.png` (castle gate legs — straight stone strips), `tile_0120.png`–`tile_0122.png` (castle wing bases), and `tile_0126.png` (castle brick). The guide's centre-right window guard is from Kenney's separate Tiny Dungeon pack (not included in this local Tiny Town download); `tile_0102.png` is used in that window frame instead. The towers' dark side outline is a 3px SVG stroke in the Sample's border colour (`#3f2631`). They are all under `assets/kenney-tiny-town/Tiles/`.

## Kenney Tiny City (modern building)

The AI / ML Lab uses the modern glass-building tiles from [Tiny City](https://kenney.nl/assets/tiny-city), found through [Kenney's city-tagged assets](https://kenney.nl/assets/tag:city). The asset page identifies Kenney as creator, lists 2D/Tiny, pixel, map, city and building tags, 130 assets at 16×16, released October 19, 2026, CC0. The downloaded pack's `License.txt` independently identifies Kenney as creator/distributor, creation date 11-10-2026, and [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

- Downloaded pack: `assets/kenney-tiny-city.zip` (89,484 bytes), extracted to `assets/kenney-tiny-city/`.
- `Preview.png`, `Sample.png`, `Tilesheet.txt` and all 132 individual tile PNGs were inspected before use. The modern glass-lab building is a 3×3 frame at 32px tiles, test-rendered against alternatives before applying: top corners/edge `tile_0006.png`, `tile_0007.png`, `tile_0010.png`; glass sides and fill `tile_0018.png`, `tile_0019.png` (not embedded), `tile_0020.png`; pane mullions `tile_0073.png`; bottom corners/edge `tile_0030.png`, `tile_0031.png`, `tile_0032.png`; entrance door overlay `tile_0058.png`. They are embedded locally in `scene.svg` (defs `c0006`–`c0073`) and are under `assets/kenney-tiny-city/Tiles/`.

## Notes

- Pokémon imagery is Nintendo/Game Freak property; Pokémon Database hosts and indexes the game sprites. Individual sprite artist credits are not listed on the linked gallery pages.
- The scene embeds local copies of the cited Pokémon sprites and Kenney tiles; it does not hotlink Pokémon Database, Kenney, or Pinterest.
- The external Markdown links in the profile UI point only to the owner's requested public social profiles; asset credits stay in this file.
