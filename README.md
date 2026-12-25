# Actually Additions (Unofficial Marrow Port)

![Actually Additions Empowerer running on standalone Minecraft 26.4.1](docs/cover.webp)

Unofficial, clean-room [Marrow](https://marrowmc.com) port of [Actually Additions](https://github.com/Ellpeck/ActuallyAdditions) (`v1.3.26`, commit `cd9d9c63254f471f966ee51b078afdf47af5f852`, MIT) written in Blood `0.0.23` for unmodified vanilla Minecraft `26.4.1`.

> **Unofficial port notice:** This project is not made by, endorsed by, or affiliated with Ellpeck, Mrbysco, Flanks255, or the upstream Actually Additions contributors. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.

## What's Included (`v0.0.1`)

Full functional parity with upstream `v1.3.26` (`78` done, `1` external-mod `n/a`, `0` blocked in `PARITY.md`):

- **Content:** 125 blocks (117 block-item blocks, 4 crops, 4 oil fluid blocks), 231 items (including 4 oil buckets, plus 25 pre-charged energy variants in the creative tab), 4 fluids, 1 entity (`worm`), 1 damage type (`atomicreconstructor`), 1 villager POI and profession (`engineer` with levels 1 to 4 trades), 4 Loom banner patterns, 5 sound events, 1 creative tab, 1 keybind, 259 crafting/smelting/stonecutting/custom recipes, 276 machine recipes, 123 loot tables, 19 advancements, and `en_us` / `zh_cn` locales.
- **Lasers and Infusion:** Atomic Reconstructor with all 6 lenses (conversion, color, certain death, killer with player-attributed drops and XP, detonation, disenchanting, and miner), Empowerer with 4 Display Stands, and 6 Laser Relays (energy, fluid, item, and advanced item) with range and invisibility upgrades and 3D beams.
- **Power and Oil:** Canola Press, Fermenting Barrel, Oil Generator, 4 flowing oils with in-world canola seed infusion, Coal Generator (all vanilla and modded furnace fuels with crafting remainders), Leaf-Eating Generator, Bio Reactor, Heat Collector, Energizer, Enervator, and Battery Box.
- **Machines and Automation:** Crusher and Double Crusher, Powered Furnace (all vanilla and modded smelting recipes), Farmer (till, plant, and harvest), Feeder (animal breeding), Breaker, Long-Range Breaker, Placer, Vertical Digger (all or ores-only), Fluid Collector and Fluid Placer, Shock Absorber (explosion protection), Ranged Collector, Precision Dropper, Lava Factory, Coffee Maker, Experience Solidifier, Firework Box, Item Interface, Hopping Item Interface, all 6 Phantomfaces with Phantom Boosters, and owner-only Player Interface.
- **Tools, Gear, and Gadgets:** 16 Drills with 9 upgrades, 5 Batteries, 6 AIOTs, Crafting Table On A Stick (with optional keybind), Traveler's Sack and Void Sack (with auto-insert on pickup), Item Filter, Item Tag (0-XP anvil rename and editor GUI), Ring of Magnetizing, Ring of Growth, Wings of the Bats, Engineer's Goggles and Infrared Goggles (8-block entity glow), Teleport Staff, Leaf Blowers, Handheld Filler, Water Bowl (evaporates in the Nether), Laser Wrench, Phantom Connector, Player Probe, Coffee Cup, Solidified Experience, Worms, and Booklet.
- **World and UI:** Black Quartz Ore, 4 wild crop patches, village Engineer House and farm crop processors, Engineer villager (`coffee_machine` job site), 16 Colored Lamps and Lamp Controller, Greenhouse Glass, global loot modifiers, native Minecraft-style GUIs, `/actuallyadditions config`, crosshair HUD, cross-mod `PortBus` (items, fluids, energy), and optional `accessories.api.v1` support.

## Credits

- **Original author:** Ellpeck
- **Upstream maintainers and porters:** Mrbysco, Flanks255, ErrorMikey
- **Upstream textures and models:** Ridanisaurus (1.20+), BootyToast, GlenthorLP, canitzp
- **Marrow port:** MarrowMC

## License

MIT. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.
