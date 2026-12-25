# Actually Additions Parity Manifest (`v1.3.26`)

- **Upstream:** `https://github.com/Ellpeck/ActuallyAdditions`
- **Pinned release:** `v1.3.26` (Minecraft `1.21.1`, NeoForge `21.1.233`, published `2026-06-19`)
- **Pinned commit SHA:** `cd9d9c63254f471f966ee51b078afdf47af5f852`
- **License:** MIT (`LICENSE-UPSTREAM`, blob `4595df5a347c2c8f7083c92574614b6db7b9d879`; relicensed by Ellpeck in `#1391` / `9d6118ef` / `717199ea`)
- **Target:** Standalone Marrow (`v0.3.9+`, `691` opcodes, Blood `0.0.22`), unmodified vanilla Minecraft `26.4.1`
- **Resource namespace:** `actuallyadditions`
- **Status:** `SHIPPED` (`v0.0.1`; `78` `done`, `0` `blocked`, `0` `todo`, `1` `n/a` of `79` rows; zero stubs or fake workarounds)

## Upstream Exact Counts (`v1.3.26`)

| Surface | Upstream Count | Registered in Port | Notes |
| --- | ---: | ---: | --- |
| Blocks (with block-item) | 117 | 117 | `crate_small` is commented out in upstream `v1.3.26` |
| Crop blocks | 4 | 4 | `canola`, `rice`, `flax`, `coffee` (`age` `0..7`) |
| Fluid `LiquidBlock`s | 4 | 4 | Auto-registered by `TBL_FLUID` + `MFLX` (`125` total blocks) |
| BlockEntity types | 46 | 46 | All 46 `MK_*` kinds in `ActuallyBlocks.registerCapabilities` |
| Non-block items | 110 | 110 | All active `ActuallyItems.ITEMS` entries |
| Fluid bucket items | 4 | 4 | `231` total items (`117 + 110 + 4`) |
| Fluids | 4 | 4 | `canola_oil`, `refined_canola_oil`, `crystallized_oil`, `empowered_oil` |
| Entities | 1 | 1 | `actuallyadditions:worm` (`ENT_NON_LIVING`) |
| Damage types | 1 | 1 | `actuallyadditions:atomicreconstructor` (`#minecraft:bypasses_armor`) |
| Banner patterns | 4 | 4 | `book`, `drill`, `leaf_blo`, `phan_con` (`minecraft:provides_banner_patterns` + `#minecraft:loom_patterns`) |
| Sound events (`.ogg` files) | 5 (4) | 5 (4) | `coffee_machine`, `crusher`, `duh_duh_duh_duuuh`, `reconstructor`, `villager.work_engineer` |
| Creative tabs | 1 | 1 | `actuallyadditions:tab` (icon `booklet`; 231 base + 25 pre-charged `ItemEnergy` variants) |
| Keybinds | 1 | 1 | `crafting_stick_open` (unbound by default) |
| Commands | 0 | 1 (client) | `/actuallyadditions config` convenience alias for `OPEN_CONFIG` |
| Vanilla-serializer recipes | 239 | 234 + 5 custom | 4 `tinyCoal` + 1 `lens_of_the_killer` moved to `marrow:custom_crafting` |
| `copy_nbt` / `copy_nbt_shapeless` | 4 / 16 | 20 | `marrow:custom_crafting` (`.CraftEval`) preserving `meta_id` |
| Custom machine recipes | 276 | 276 | 26 laser, 13 empower, 49 crushing, 128 color_change, 45 mining_lens (20 core + 25 optional-mod), 9 coffee, 4 liquid_fuel, 1 fermenting, 1 pressing |
| External-mod compat recipes | 5 | 0 (`n/a`) | 4 `immersiveengineering:cloche`, 1 `mekanism:crushing` |
| Loot tables | 123 | 123 | 121 block + `engineer_house` + `worm_drop` (migrated to `26.4.1` schema) |
| Advancements | 19 | 19 | 18 progression + 1 recipe advancement |
| Tags | 81 | 81 + 6 | Plus `c:milk`, `c:ore_bearing_ground/netherrack`, `minecraft:loom_patterns`, 3 `accessories` tags (`curios` mapped to `accessories`) |
| Locales (active JSON) | 2 | 2 | `en_us.json`, `zh_cn.json` (7 legacy 1.12 `.lang` files are unused in `1.21.1`) |
| Villager POI / Profession | 1 / 1 | 1 / 1 | `engineer` (`coffee_machine` job site via `MPOI`/`MVPR`, 4 `trade_set`s, 11 `villager_trade`s for levels 1..4) |

## Feature-by-Feature Matrix

| ID | Feature / Surface | Status | Notes / Gap Reference |
| --- | --- | --- | --- |
| `BLK-01` | 4 casings (`wood`, `iron`, `ender`, `lava_factory`) | `done` | Exact hardness, blast resistance, sounds, tags, recipes |
| `BLK-02` | 6 crystal blocks + 6 empowered crystal blocks (glint) + 6 crystal clusters (6-way, light 7) | `done` | `MSH2` 6-way rotated shapes, amethyst sounds, silk-touch/shard loot |
| `BLK-03` | 16 colored lamps (`lamp_<color>`, `lit`, light 15) + `lamp_controller` | `done` | Empty-hand RMB toggle, dye RMB recolor, `MBLX_NEIGHBOR_EVENT` BFS flood-fill (cap 256) |
| `BLK-04` | `black_quartz_ore` + 7 decorative bases + 7 walls + 7 slabs + 7 stairs | `done` | Native `MBLB` `Wall`/`Slab`/`Stairs`, stonecutting + crafting recipes |
| `BLK-05` | `tiny_torch` (light 12, 5-way wall/floor, no collision) | `done` | `MSH2` outline-only shapes, `PUSH_POPPED`, `facing=down` fallback variant for clean logs |
| `BLK-06` | `greenhouse_glass` (daytime sky-check, 3x bonemeal below + `level_event(2005)`) | `done` | Growth, `MBLX_PROPAGATES_SKYLIGHT`, and `MBLX_SKIP_SAME_NEIGHBOR` active (upstream inset 1..15 Blockbench model) |
| `BLK-07` | 4 crops (`canola`, `rice`, `flax`, `coffee`, `age 0..7`) | `done` | `BLK_CROP`, `MBSP` `age`, `MBLX_RANDOM_TICKS`, `MBLX_BONEMEALABLE`, neighbor break, seed planting, `26.4.1` loot |
| `BLK-08` | `phantom_booster` (up to 3 stacked, doubles range per booster) | `done` | Used by all 6 Phantomfaces, `player_interface`, and `vertical_digger` |
| `FLD-01` | 4 `TBL_FLUID` + `MFLX` oils + 4 `*_oil_bucket`s + `.Dispense` + vanilla bucket pickup | `done` | `canola_oil`, `refined_canola_oil`, `crystallized_oil`, `empowered_oil`; clean-room 16x16 bucket overlays |
| `FLD-02` | In-world canola seed oil infusion (`crystallized` / `empowered_canola_seed`) | `done` | `MFLX_ENTITY_INSIDE_EVENT` + atomic `entity_item_take(1)` on source blocks |
| `MCH-01` | `atomic_reconstructor` + default conversion lens (3x3 block + atomic `ItemEntity`, 3D beam, sound) | `done` | 300k CF (configurable), 1000 CF/shot, 100t auto or redstone pulse, keeps energy & `pulse_mode` |
| `MCH-02` | `lens_of_color` (128 recipes, 200 CF, 10 blocks, cycling beam color) | `done` | Converts blocks and `ItemEntity` stacks |
| `MCH-03` | `lens_of_certain_death` (350 CF/entity, 20 dmg, `atomicreconstructor` damage type) | `done` | Bypasses armor via `#minecraft:bypasses_armor` |
| `MCH-04` | `lens_of_the_killer` (2500 CF/entity, 20 dmg, player-attributed kill drops/XP) | `done` | `WorldWrite.apply_damage_ex` with `DMG_EX_AS_PLAYER` (20 dmg `player_attack`, player-only loot and XP orbs) |
| `MCH-05` | `lens_of_detonation` (250k CF, radius 10, fire, `ExplosionInteraction.NONE`) | `done` | `WorldWrite.explode` (power `10.0`, `EXPLODE_FIRE`, no `EXPLODE_BLOCKS` matching `ExplosionInteraction.NONE`) |
| `MCH-06` | `lens_of_disenchanting` (250k CF, strips 1 enchantment onto `minecraft:book`) | `done` | Uses `item_enchantments_for` + `Data.registry_ids("minecraft:enchantment")` + `component_intern_snbt` |
| `MCH-07` | `lens_of_the_miner` (configurable 60k CF, 45 weighted recipes, `level_event(2001)`) | `done` | 20 core + 25 optional-mod (gated on `item_to_block`) |
| `MCH-08` | `empowerer` + `display_stand` (4 cardinal stands at dist 3, 80k CF/stand, 13 recipes) | `done` | Unordered 4x4 matching, atomic 4-stand consume, 3D floating items + colored beams |
| `MCH-09` | `crusher` & `crusher_double` (60k CF, 40 CF/t, 100t/150t, 49 recipes, `auto_split`, `lit`, sound) | `done` | Primary + chance secondary output, GUI, `PortBus`, keeps energy |
| `MCH-10` | `powered_furnace` (30k CF, 25 CF/t, 80t, dual-slot, `auto_split`, `lit`) | `done` | Full vanilla + modded `RecipeType.SMELTING` via `WorldRead.match_cooking` (`COOKING_SMELTING`), preserving `meta_id` |
| `MCH-11` | `coal_generator` (60k CF, 20 CF/t, 80 CF/t out) | `done` | Full `DataComponents.COOKING_FUEL` lookup and crafting remainders (e.g. lava bucket -> bucket) via `WorldRead.item_fuel_info` |
| `MCH-12` | `oil_generator` (50k CF, 2000 mB, configurable transfer, 4 `liquid_fuel` recipes) | `done` | Bucket RMB, GUI, `PortBus`, keeps energy & fluid |
| `MCH-13` | `canola_press` (40k CF, 2000 mB, 35 CF/t, 30t, 80 mB/canola) | `done` | Auto-pushes fluid to neighbors, bucket RMB, GUI, `PortBus`, keeps energy & fluid |
| `MCH-14` | `fermenting_barrel` (2x 2000 mB, 100t, 80 mB canola -> refined) | `done` | Zero energy, auto-pushes output fluid, bucket RMB, GUI, `PortBus`, keeps fluids |
| `MCH-15` | `leaf_generator` (35k CF, 450 CF/t out, configurable cooldown/CF/area) | `done` | Consumes `#minecraft:leaves` in area, keeps energy |
| `MCH-16` | `bio_reactor` (200k CF, 800 CF/t out, 8 slots, `(2n)^2` CF/t, `200 - floor(1.8^n)` t) | `done` | Accepts food, `#c:seeds`, `#minecraft:saplings`, plant/bonemealable blocks |
| `MCH-17` | `heat_collector` (30k CF, 80 CF/t out, 40 CF/t with >= 4 adjacent lava/magma) | `done` | 1/200 neighbor consume every 1000t |
| `MCH-18` | `energizer` & `enervator` (50k CF, 1000 CF/t, charge/discharge `ItemEnergy`) | `done` | Moves completed item from slot 0 to slot 1, syncs Drill components |
| `MCH-19` | `battery_box` (1 slot, RMB swap, proxies battery CF, 3D floating battery) | `done` | Pushes energy to neighbors and exposes `PortBus` |
| `MCH-20` | `lava_factory_controller` (300k CF, 150k CF/lava, 200t, 4-casing multiblock) | `done` | Places `minecraft:lava[level=0]` above controller |
| `MCH-21` | `coffee_machine` (300k CF, 4000 mB water, 300 bean cache, 11 slots, 9 ingredients, sound) | `done` | Brews `coffee_cup` with stacked effects capped at `max_amplifier` |
| `MCH-22` | `xp_solidifier` (2 slots, radius-5 orb pull, 9 GUI buttons `1..64, All`) | `done` | Exact integer XP math (`8 XP` per item), drops queued items on break |
| `MCH-23` | `ranged_collector` (6 slots + 12-slot filter, radius 6) | `done` | Atomic `entity_item_take`, WL/BL + NBT + `item_tag` filter |
| `MCH-24` | `dropper` (9 slots, pulse/deactivation, zero-spread `drop_item_ex`) | `done` | Keeps `pulse_mode` |
| `MCH-25` | `placer` & `phantom_placer` (9 slots, pulse/deactivation) | `done` | Places blocks natively with `WorldRead.block_can_survive` (`IN_BOUNDS | LOADED | CAN_SURVIVE`) pre-check |
| `MCH-26` | `breaker`, `long_range_breaker`, `phantom_breaker` | `done` | Atomic `WorldWrite.roll_block_loot` (`ROLL_LOOT_INCLUDE_BE`) into internal 9 slots; Long-Range Breaker covers 8 blocks at 5 CF/block |
| `MCH-27` | `vertical_digger` (200k CF, 9 slots, ores-only toggle, booster range) | `done` | Mines with `netherite_aiot` `block_tool_check_for` + `roll_block_loot` (650 CF, 1950 CF ores-only via `#c:ores`), booster range, `min_y` stop |
| `MCH-28` | `farmer` (100k CF, 12 slots, configurable area) | `done` | Tills, plants, and harvests mature AA/vanilla crops, nether wart, melon, pumpkin, sugar cane, and cactus via `roll_block_loot` (seeds `0..5`, produce `6..11`) |
| `MCH-29` | `fluid_collector` & `fluid_placer` (8000 mB, cauldrons + source blocks) | `done` | `fluid_pickup_block` / `fluid_place_block` + cauldrons for vanilla, AA oils, and modded fluids; honors `WATER_EVAPORATES` |
| `MCH-30` | `feeder` (1 slot, radius 5, threshold 30, comparator) | `done` | `WorldRead.animal_can_breed_with` (incl. tamed horses) + `WorldWrite.animal_set_in_love` + heart particles, 100t timer, threshold 30 |
| `MCH-31` | `firework_box` (20k CF, 500 CF/shot, customizable GUI, `spawn_entity_nbt`) | `done` | Spawns real `minecraft:firework_rocket` with `minecraft:fireworks` component |
| `MCH-32` | `shock_suppressor` (300k CF, 300 CF/target, range 5) | `done` | `.ExplosionDetonate` + `explosion_targets`/`explosion_remove` (radius 5, 300 CF/target; prioritizes solid blocks, then entities, then air) |
| `MCH-33` | `phantom_itemface`, `phantom_liquiface`, `phantom_energyface`, `phantom_redstoneface` | `done` | Strict self/cycle/phantom-chain/dim/range guard; `redstone_set_sided` on redstoneface |
| `MCH-34` | `player_interface` (30k CF, range 32 + boosters, owner-only) | `done` | Bound UUID, online/alive/same-dim/in-range/powered check, 36 main slots via `PortBus` |
| `MCH-35` | 6 `laser_relay*` (energy 1k/10k/100k, 5%/8%/10% loss, fluid, item, adv item) + upgrades | `done` | BFS cycle guard, exact loss conservation, 15/35 range, invisibility, compass mode/priority, 3D beams |
| `MCH-36` | `item_interface` & `hopping_item_interface` | `done` | Routes items across Item Laser Relay networks by priority + filters, cross-mod `PortBus` |
| `ITM-01` | 16 `drill_*` + 9 `drill_upgrade_*` (5-slot GUI, 3x3/5x5, speed/silk/fortune/placer) | `done` | Dynamic `minecraft:tool` + `minecraft:enchantments` via `component_intern_snbt`, 3D wireframe |
| `ITM-02` | 5 batteries (`single`..`quintuple`, 200k..2M CF, sneak-RMB auto-charge) | `done` | Charges inventory & works in optional `accessories` `charm` slot |
| `ITM-03` | 6 `*_aiot` (wood..netherite, `4x` durability, strip/path/till, `mineable/aio`) | `done` | Netherite is fireproof |
| `ITM-04` | `laser_wrench` & `phantom_connector` | `done` | `ITEM_USE_FIRST`, stores coords in `MCP1`, tooltips, actionbar feedback |
| `ITM-05` | `teleport_staff` (250k CF, 100-block raycast, `200 + 200*sqrt(manhattan)` CF) | `done` | Atomic energy deduction, enderman teleport sound |
| `ITM-06` | `leaf_blower` & `advanced_leaf_blower` | `done` | Continuous use (`EV_FLAG_ITEM_USE_TICK`), breaks plants (and leaves when advanced) |
| `ITM-07` | `handheld_filler` (500k CF, 1500 CF/block, 2-corner + selected block, 3D box) | `done` | Bounded 32x32x32, consumes blocks in survival |
| `ITM-08` | `water_bowl` (vanilla `bowl` RMB on water source, place, spill unless sneaking) | `done` | Fill, place, and walk-spill via `fluid_place_block`; evaporates with fizz and smoke in the Nether (`WATER_EVAPORATES`) |
| `ITM-09` | `travelers_sack` (28 slots + 4-filter) & `void_sack` (4-filter) | `done` | `minecraft:container`, GUI, slot lock, no-self-nesting, and `.ItemPickup` `auto_insert` (skips selected and open slot) |
| `ITM-10` | `filter` (24-slot ghost filter) | `done` | WL/BL + NBT toggles, `item_tag` support |
| `ITM-11` | `item_tag` (tag filter item) | `done` | Tooltip, RMB editor GUI, and 0-XP `.AnvilEval` rename validated with `Data.tag_entries` (Survival 0-XP pickup verified live) |
| `ITM-12` | `ring_of_magnetizing` (200k CF, 50 CF/item, sneak-RMB toggle, `accessories` `ring`) | `done` | Pulls items to player; skips items with `ED_FLAG_PICKUP_DELAY` via `WorldRead.entity_details` |
| `ITM-13` | `ring_of_growth` (1M CF, 300 CF/tick, 45 random ticks / 30t in 7x7x7) | `done` | Main-hand 7x7x7 scan (every 30t, not sneaking), up to 45 `WorldWrite.random_tick_block` pulses at 300 CF each + `level_event(2005)` |
| `ITM-14` | `wings_of_the_bats` (800t flight, 2/t ground & 10/t ceiling recharge) | `done` | Uses `player_set_move` + `PLAYER_FLAG_FLYING` (note: upstream `v1.3.26` had `if (false && ...)`) |
| `ITM-15` | `engineers_goggles` & `engineers_goggles_advanced` (`26.4.1` equipment asset) | `done` | Both equip & reveal invisible laser links; `advanced` applies 8-block client-only glow via `Gpu.set_entity_glow_overrides` (helmet + `accessories` `face`) |
| `ITM-16` | `crafter_on_a_stick` + `crafting_stick_open` keybind | `done` | Opens portable vanilla 3x3 `CraftingMenu` via `WorldWrite.open_vanilla_menu(pid, VANILLA_MENU_CRAFTING)` (RMB + server-checked keybind) |
| `ITM-17` | `coffee_cup` (3 sips, nutrition 8, always edible, brewed effects -> `empty_cup`) | `done` | `EV_FLAG_ITEM_FINISH_USE` |
| `ITM-18` | `solidified_experience` (8 XP, sneak-RMB full stack, `solidXPOrbs` config) | `done` | Exact integer `player_add_xp` or `spawn_xp_orb` |
| `ITM-19` | `player_probe` (entity interact -> bind `player_interface`) | `done` | Ignores sneaking target player |
| `ITM-20` | `worm` item + `actuallyadditions:worm` entity (`snail mail` model select) | `done` | Hoe-till 5% drop, placement, 3x3 farmland hydration, 3D render, and 5% crop `random_tick_block` every 50t + `level_event(2005)` |
| `ITM-21` | `tiny_coal` & `tiny_charcoal` (200t fuel, config-gated 1<->8 recipes) | `done` | `ItemExtras.fuel_burn_ticks = 200` + `.CraftEval` |
| `ITM-22` | 4 banner pattern items (`drill`, `leaf_blo`, `phan_con`, `book`) | `done` | `item_set_default_components_snbt` attaches `minecraft:provides_banner_patterns` + `#minecraft:loom_patterns` tag; works in vanilla Loom |
| `ITM-23` | `booklet` (root advancement, first-craft grant) & `crate_keeper` & crafting mats | `done` | Patchouli booklet UI is `n/a` (optional external mod); `crate_keeper` is inert in upstream `v1.3.26` |
| `ITM-24` | 4 seeds + compostables (`canola`/`rice`/`coffee_beans`/`flax_seeds` 0.65, `canola_seeds`/`rice_seeds` 0.30) | `done` | `ItemExtras.compost_chance_bps` |
| `WLD-01` | `black_quartz_ore` + 4 wild crop patches (`HOOK_CHUNK_GEN`, config-gated) | `done` | 8 veins/chunk size 6 trapezoid Y `-25..45`; biome-temp & water-adjacent crop patches |
| `WLD-02` | Village `andrew_period_house` (5 pools + `engineer_house` processor) + 5 `farm_*` crop rules | `done` | `data/actuallyadditions/marrow_worldgen/{pool,processor}_additions.json` |
| `WLD-03` | `engineer` `PoiType`, `VillagerProfession`, & levels 1..4 trades | `done` | `MPOI` + `MVPR` `actuallyadditions:engineer` (`coffee_machine`, `villager.work_engineer`), required `acquirable_job_site` tag, levels 1..4 `TradeSet`s |
| `LOT-01` | `bat_loot`, `dungeon_loot` (9 chest tables), spider cobweb drop | `done` | `HOOK_LOOT_MODIFY` with `LOOT_FLAG_KILLER_IS_PLAYER` & `tool_looting` |
| `UI-01` | 27 native `#C6C6C6` container/item screens + `OPEN_CONFIG` 3-tab screen + crosshair HUD | `done` | `kit_vanilla`, `Ui.r#region` exclusions, 2-step `Escape`, safe cursor refund, zero ghost screens |
| `UI-02` | Pre-charged `ItemEnergy` stacks in `actuallyadditions:tab` + 9-byte `marrow:energy` bar | `done` | 25 fully charged `ItemEnergy` stacks appended via `Ui.component_intern_client` + `Ui.creative_tab_set_stacks`; 9-byte `marrow:energy` bar + custom-GUI CF tooltip |
| `CFG-01` | `CommonConfig` + `ClientConfig` (`.bcfg` persistence + config screen) | `done` | `doUpdateCheck` omitted (no external network check); `superDuperHardRecipes` unused in upstream `v1.3.26` |
| `EXT-01` | Optional Patchouli booklet GUI, IE Cloche (4), Mekanism Crushing (1), Repurposed Structures | `n/a` | External third-party mods not present in standalone Marrow |
| `EXT-02` | Optional `accessories.api.v1` IPC (replaces upstream Curios) | `done` | `charm`, `ring`, `face` tags + live IPC for batteries, magnet ring, wings |

## Summary

- **Total rows:** `79` (`78` `done`, `0` `blocked`, `0` `todo`, `1` `n/a`)
- **Upstream `v1.3.26` scope note:** Legacy 1.12 features absent from upstream `v1.3.26` (`crate_small` commented out, Item Repairer removed, Jam Guy villager removed) are not part of `v1.3.26`. `EXT-01` covers optional external mods (Patchouli booklet GUI, Immersive Engineering Cloche, Mekanism Crushing, Repurposed Structures).
- **Verified on standalone Minecraft `26.4.1`:** `marrow check . --strict-wiring` (`0` violations), `marrow test .` (`16/16`), `marrow fuzz` (`0` traps, `0` violations across `20,000` steps at `0.05` and `20,000` steps at `0.25`, `121/121` blocks), and 4 live headless E2E suites (`01_full_gameplay_720p`, `02_ultrawide_1440p`, `03_coload_storagedrawers_720p`, `04_pillar_o_parity_720p`).
