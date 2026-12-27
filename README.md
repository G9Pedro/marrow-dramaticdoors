# Dramatic Doors (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Dramatic Doors in the game](./docs/cover.webp)

![closeup](./docs/closeup.webp)

![items](./docs/items.webp)
<!-- /pictures -->

Tall doors, three blocks high, and short doors, one block high, for every Minecraft door: the woods
(with pale oak and poplar), iron, and copper at every stage, waxed or not. 44 doors.

This is an unofficial port for Marrow. It is not made by, endorsed by, or affiliated with the authors
of [Dramatic Doors](https://github.com/Kitteh6660/DramaticDoors). The code was written new in Blood after the behaviour of the upstream mod.

## Doors

- Craft 3 doors in a column for 2 tall doors. Cut 1 door on a stonecutter for 2 short doors.
- Open by hand or with redstone. Iron doors need redstone.
- Copper doors oxidize. Sneak and use honeycomb to wax them, or an axe to scrape them.
- Villagers, piglins and witches open wooden and copper doors that they press against.
- A door placed beside a like door gets the other hinge.

## Settings

- Waterloggable doors (on): a door placed in water keeps the water.
- Double doors open together (off): opening one door also opens the mirrored one beside it.

## Better than the original

- Double doors can open together without a second mod.
- The doors and their item icons are built from parts of Minecraft's own door pictures in your game, so a resource
  pack that changes Minecraft's doors changes these too.

## Install

In the Marrow launcher, or `marrow add dramaticdoors`.

## Status

Its in-game test, [`tests/e2e/dramaticdoors.json`](./tests/e2e/dramaticdoors.json), passes in the real Minecraft 26.4.1.

Tests pass in Marrow's simulator. Doors for other mods are left out. See `PARITY.md`.

## Licence

MIT. Upstream's licence is in `LICENSE-UPSTREAM`. See `THIRD_PARTY_NOTICES.md`.
