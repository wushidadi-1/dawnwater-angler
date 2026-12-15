# Dawnwater Angler

A complete fishing game in a single HTML file. No build step, no
libraries, no network — open `index.html` in any modern browser and
fish.

![Fighting a fish](1-fight.png)

## How to play

- **Cast** — hold SPACE or the mouse button to charge, release to
  throw. Where the bobber lands matters: shallow reeds, open water,
  or the deep channel each hold different fish.
- **Bite** — watch the bobber and press the moment it dips.
- **Fight** — hold to reel while keeping line tension inside the
  green band. Ease off when the fish surges, or the line snaps.
- **Shop (B)** — spend coins on rod, bait and line upgrades. Better
  gear casts farther, draws rarer fish, and forgives tension spikes.
- **Log (L)** — every catch is recorded with species and weight.

Six species from bluegill to the legendary golden koi, each with its
own zone, weight range, price and fight behaviour. The light shifts
from dawn to dusk across a four-minute day, and the bite rate follows
the light.

![Casting at dawn](2-cast.png)
![Catch card and log](3-catch.png)
![Tackle shop](4-shop.png)

## Controls

| Action | Keys / mouse |
| --- | --- |
| Charge and cast | Hold and release SPACE or mouse |
| Strike on the bite | SPACE or click |
| Reel / ease off | Hold / release SPACE or mouse |
| Tackle shop | B |
| Catch log | L |

Touch works too: press, hold and release.

## About the code

Everything lives in `index.html`: the species table, shop ladders,
canvas renderer and the game state machine, about 900 lines of
dependency-free JavaScript. The maintainer develops it as small
modules (species, shop, render, main) and ships the single-file
build so anyone can play it offline.

## License

MIT — see [LICENSE](LICENSE).
