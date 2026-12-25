# Third-Party Notices

`MarrowMC/actuallyadditions` is an **unofficial Marrow port** of **Actually Additions** for standalone Marrow on Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Ellpeck, Mrbysco, Flanks255, or the upstream Actually Additions contributors.

## Upstream Project

- **Name:** Actually Additions
- **Repository:** https://github.com/Ellpeck/ActuallyAdditions
- **Pinned tag:** `v1.3.26` (Minecraft `1.21.1`, published `2026-06-19`)
- **Pinned commit SHA:** `cd9d9c63254f471f966ee51b078afdf47af5f852`
- **License:** MIT (verbatim copy in `LICENSE-UPSTREAM`, blob SHA `4595df5a347c2c8f7083c92574614b6db7b9d879`)
- **Relicensing provenance:** Originally distributed under the custom Actually Additions License (1.12.2 and earlier). Original author Ellpeck relicensed the project to MIT in commit `9d6118ef27fc514c6e7ed2a388d6d5fa4804487d` (2020-09-06) and requested MIT across all active branches in issue `#1391` (2024-03-04); maintainer Mrbysco replaced `LICENSE.md` with `LICENSE` (MIT) in commit `717199ea88da4fce69ee11a2facec395246e945d`. `neoforge.mods.toml` declares `license="MIT"`.
- **Credits (from upstream `neoforge.mods.toml`):**
  - Author: Ellpeck
  - Textures and Models: BootyToast, GlenthorLP, canitzp
  - 1.20+ Textures: Ridanisaurus
  - Porters and Maintainers: Flanks255, Mrbysco, ErrorMikey

## Included Upstream Assets & Data

All Blood (`.blood`) source code in this repository is written clean-room from scratch. The following MIT-licensed static resources are imported from `Ellpeck/ActuallyAdditions` at `cd9d9c63254f471f966ee51b078afdf47af5f852` and migrated to Minecraft `26.4.1` formats:

- Block, item, fluid, banner, shield, engineer villager profession, and goggles equipment textures (`assets/actuallyadditions/textures/`) and mod icon (`pics/logoSquare.png` -> `assets/actuallyadditions/icon.png`).
- Blockstates and block/item models (excluding NeoForge `fluid_container` bucket models, replaced with `minecraft:item/bucket` plus clean-room 16x16 fluid-overlay PNGs).
- Sound files (`coffee_machine.ogg`, `crusher.ogg`, `duh_duh_duh_duuuh.ogg`, `reconstructor.ogg`) and `sounds.json`.
- Localizations (`en_us.json`, `zh_cn.json`).
- Recipes, loot tables, advancements, tags, banner patterns, damage type, processor list, and `andrew_period_house.nbt`.

## Excluded Upstream Files

- `src/main/java/de/ellpeck/actuallyadditions/mod/util/crafting/RecipeHandler.java`: commented-out legacy 1.12 file carrying `CC-BY-NC-ND-4.0` (Biomes O' Plenty Team). Excluded and not ported.
- `src/main/java/de/ellpeck/actuallyadditions/data/StructureUpdater.java`: datagen-only helper carrying `Blu's License of Common Sense` (BluSunrize / malte0811). Excluded and not ported.
- `src/main/resources/assets/actuallyadditions/textures/gui/**`: upstream GUI sheets and booklet screenshots. Excluded; all in-game screens are rendered natively with Marrow's pixel-art 9-slice bevel widgets.
- `src/main/resources/assets/actuallyadditions/textures/models/armor/**` (except `goggles_layer_1.png`): unused legacy 1.12 armor textures.
- `src/main/resources/assets/actuallyadditions/lang/*.lang`: 7 unused legacy 1.12 `.lang` files.
- `patchouli_books/**`, `curios/**`, and external-mod compat recipes (`immersiveengineering:cloche`, `mekanism:crushing`).
- All upstream Java source files, Gradle scripts, and binaries.
