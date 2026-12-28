# Changelog

## 2026-12-27 v0.0.2

### Highlights

- Water Bowls work again on Marrow `v0.3.17` and newer: right-clicking water with a bowl fills it. ([#6](https://github.com/MarrowMC/actuallyadditions/pull/6))
- Fluids are counted correctly when they move between this mod and other mods. Before, amounts could be off by a factor of 81. ([#10](https://github.com/MarrowMC/actuallyadditions/pull/10))
- Machines can take a fluid from tanks of other mods without knowing beforehand which one is in there. ([#10](https://github.com/MarrowMC/actuallyadditions/pull/10))
- Requires Marrow `v0.3.17`.

**Full Changelog**: https://github.com/MarrowMC/actuallyadditions/compare/v0.0.1...v0.0.2

## 2026-12-26 v0.0.1

Initial unofficial Marrow port of Actually Additions `v1.3.26` for standalone Minecraft `26.4.1`.

### Highlights

- Full standalone port of Actually Additions `v1.3.26` with 125 blocks, 231 items, 4 oil fluids, 46 machine types, 276 machine recipes, 259 crafting and custom recipes, and the Engineer villager.
- Native Minecraft-style GUIs, 3D laser and Empowerer beams, crosshair energy HUD, `/actuallyadditions config`, and cross-mod `PortBus` support for items, fluids, and energy.
- Fault-safe inventory, slot-click, and block-break handling verified with `marrow fuzz` (0 traps and 0 violations across 40,000 total steps).

### Machines and Automation

#### Improvements

- Added the Atomic Reconstructor with conversion, color, certain death, killer (player-attributed drops and XP), detonation, disenchanting, and miner lenses, plus the Empowerer and 4 Display Stands.
- Added the full canola oil and power chain: Canola Press, Fermenting Barrel, Oil Generator, 4 flowing oils with in-world seed infusion, Coal Generator (all furnace fuels and remainders), Leaf-Eating Generator, Bio Reactor, Heat Collector, Energizer, Enervator, and Battery Box.
- Added Crusher, Double Crusher, Powered Furnace (all vanilla and modded smelting recipes), Farmer (till, plant, and harvest), Feeder (automatic animal breeding), Breaker, Long-Range Breaker, Placer (with placement survival checks), Vertical Digger, Fluid Collector, Fluid Placer, Shock Absorber (radius-5 explosion filtering), Ranged Collector, Precision Dropper, Lava Factory, Coffee Maker, Experience Solidifier, and Firework Box.
- Added all 6 Laser Relays (energy, fluid, item, and advanced item) with upgrades, Item Interface, Hopping Item Interface, all 6 Phantomfaces with Phantom Boosters, and the owner-only Player Interface.

### Items, Gear, and World

#### Improvements

- Added 16 Drills with 9 upgrades, 5 Batteries, 6 AIOTs, Crafting Table On A Stick (portable 3x3 crafting menu plus keybind), Traveler's Sack and Void Sack (with pickup auto-insert), Item Filter, and Item Tag (0-XP anvil rename and editor screen).
- Added Ring of Magnetizing (respects pickup delay), Ring of Growth, Wings of the Bats, Engineer's Goggles and Infrared Goggles (8-block client-side entity glow), Teleport Staff, Leaf Blowers, Handheld Filler, Water Bowl (evaporates in the Nether), Laser Wrench, Phantom Connector, Player Probe, Coffee Cup, Solidified Experience, Worms, and Booklet.
- Added all 4 Loom banner patterns (Drill, Leaf Blower, Phantom Connector, and Manual), 25 pre-charged energy item variants in the Actually Additions creative tab, and CF energy lines on custom-screen item tooltips.
- Added Black Quartz Ore, 4 crops and wild crop patches, Greenhouse Glass, 16 Colored Lamps with Lamp Controller, decorative Black Quartz and Ethetic blocks, the Engineer villager POI and profession (levels 1 to 4 trades), village Engineer House and farm crop processors, and optional `accessories` slot support.
