# Actually Additions (Unofficial Marrow Port)

Unofficial, clean-room [Marrow](https://marrowmc.com) port of [Actually Additions](https://github.com/Ellpeck/ActuallyAdditions) (`v1.3.26`, commit `cd9d9c63254f471f966ee51b078afdf47af5f852`, MIT) written in Blood `0.0.22` for unmodified vanilla Minecraft `26.4.1`.

> **Unofficial port notice:** This project is not made by, endorsed by, or affiliated with Ellpeck, Mrbysco, Flanks255, or the upstream Actually Additions contributors. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.

## Status

**Working slice pushed untagged (`BLOCKED_ON_CORE`).** No `v0.0.1` release tag will be cut until every blocked row in `PARITY.md` is resolved in Marrow core and verified live on Minecraft `26.4.1`.

- **Registered content:** 125 blocks (117 block-item blocks + 4 crops + 4 `TBL_FLUID` oil `LiquidBlock`s), 231 items (including 4 oil buckets), 4 fluids, 1 entity (`worm`), 1 damage type (`atomicreconstructor`), 4 banner patterns, 5 sound events, 1 creative tab, 1 keybind, 259 crafting/smelting/stonecutting/custom recipes, 276 machine recipes, 123 loot tables, 19 advancements, and `en_us` / `zh_cn` locales.
- **Working now:** Atomic Reconstructor (conversion, color, certain death, disenchanting, miner lenses + 3D beam + sound), Empowerer + 4 Display Stands (3D floating items + colored beams + atomic consume), Canola Press, Fermenting Barrel, Oil Generator, 4 flowing oils + in-world seed infusion, Leaf Generator, Bio Reactor, Heat Collector, Crusher & Double Crusher, Energizer, Enervator, Battery Box, Lava Factory, Coffee Maker & 3-sip Coffee Cup, XP Solidifier & Solidified Experience, Ranged Collector, Precision Dropper, Firework Box, all 6 Laser Relays (energy/fluid/item, upgrades, 3D beams, loss conservation), Item Interface & Hopping Item Interface, Phantom Itemface/Liquiface/Energyface/Redstoneface + Phantom Booster (strict cycle/range guard), Player Interface (owner-only), 16 Colored Lamps + Lamp Controller, 4 crops, 16 Drills + 9 upgrades, 5 Batteries, 6 AIOTs, Teleport Staff, Leaf Blowers, Handheld Filler, Wings of the Bats, Laser Wrench, Phantom Connector, Filter, Player Probe, Booklet, native Minecraft GUIs + `/actuallyadditions config`, crosshair HUD, worldgen, village Engineer House & farm crop processors, global loot modifiers, `PortBus` (items/fluids/energy), and optional `accessories.api.v1` IPC.
- **Pending Marrow core primitives:** See `PARITY.md` (`55` done, `23` blocked, `1` n/a) for exact `GAP-AA-01..09` and shared `GAP-BG2-04` / `GAP-SW-*` / `GAP-ART-*` / `GAP-EXP-00` mappings.

## Credits

- **Original author:** Ellpeck
- **Upstream maintainers & porters:** Mrbysco, Flanks255, ErrorMikey
- **Upstream textures & models:** Ridanisaurus (1.20+), BootyToast, GlenthorLP, canitzp
- **Marrow port:** MarrowMC

## License

MIT. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.
