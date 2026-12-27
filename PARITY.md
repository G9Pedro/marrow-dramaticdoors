# Parity with Dramatic Doors 3.3.1 (Minecraft 1.21.1)

Upstream: [Kitteh6660/DramaticDoors](https://github.com/Kitteh6660/DramaticDoors), commit
`74e5de837466179cc39397d16bea11f6a45772dc`, MIT.

| Upstream | Here |
|---|---|
| Tall and short door for each Minecraft door | 44 doors from one table (`defs.blood`) |
| Pale oak doors, only with a mod that adds pale oak to 1.21.1 (`PaleGardenBackportCompat`) | always there: 26.4.1 has pale oak |
| No poplar (not in 1.21.1) | poplar doors added for 26.4.1 |
| Three block tall door: place, hinge, facing | `.BlockPlace`, `BEV_PLACE_CHECK` |
| Short door turns when set against a block face | same |
| One drop, all parts go, none in creative | loot table and a check in the next tick (`hooks.blood`) |
| Floor needed under a tall door | checked at placement and on neighbor change |
| Hand, redstone, sounds | same sounds, iron needs redstone |
| Waterlogging, with option | same, option applies without restart |
| Copper oxidation, waxing, scraping | `BEV_RANDOM_TICK` with vanilla's numbers, sneak click |
| Vanilla copper counts a tall or short door as copper nearby | not here: vanilla does not know our blocks |
| Lightning scrapes copper doors | not here: no operation |
| Villagers, piglins and witches use the doors | partly: they open a door they press on and it closes behind them. They do not plan a route around iron or closed doors as vanilla does, see below |
| Mobs see a closed door as a door in pathfinding | not here: a closed wooden or copper door counts as free path, iron as blocked. No operation |
| Zombies break tall wooden doors on hard | not here: needs vanilla's door block |
| Vanilla doors and fence gates can be waterlogged (option) | not here: no state can be added to vanilla blocks |
| Double doors open together with Double Doors, Couplings or Quark | own option, off by default |
| Stonecutter and woodworks sawmill recipes | stonecutter; Marrow has no woodworks |
| Fuel: 100 ticks short, 300 tall, none for nether wood | same |
| Recipe book unlocks | same |
| Game events (vibrations) on open and close | not here: no operation |
| Mirrored structures swap the hinge | not here: the host mirrors only the facing |
| Doors for other mods (Macaw, Chipped, Many Ideas, Create and about 100 more), netherite door | left out: Marrow has no such materials. Creative tabs for them too |
| `dev_mode` option | left out: it only forces those doors |
| Russian and Chinese names | left out, English only |

## Better than the original

| Item | Proof |
|---|---|
| Double doors without a second mod | test "mirrored doors open together only with the option" |

## Textures

Upstream's textures are drawn from Minecraft's. Those that are mostly Minecraft's pixels are not
shipped: the models use the `minecraft:` textures, and ten short doors are built from the two halves
of Minecraft's door. Poplar has no upstream art and uses Minecraft's poplar textures.
The rest are upstream's files under MIT.
