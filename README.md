# HuntCore Resource Pack

Java Edition resource pack (resource formats 46-104, i.e. Minecraft 1.21.4 through 26.4.1; built on pack_format 97 / 26.3) for the HuntCore server.

- `HuntCore_ResourcePack.zip` - custom gear (19 items, CMD 7101-7119), boss/mob rig parts (7201-7216), altar cores & spawn crystal (7217-7220), 12 worn armor equipment layers, Bedrock companion content.
- SHA1: `10c756e9027cf15c3837f350dc59cda04b5b5f44`

Direct URL: https://raw.githubusercontent.com/saootikim/huntcore-resourcepack/main/HuntCore_ResourcePack.zip

## Missing-texture fix (26.4.1)
- Item model definitions and model textures were referenced with the `huntcore:` namespace even though the files live in `assets/minecraft/models/item/huntcore` and `assets/minecraft/textures/item/huntcore`. They now use `minecraft:item/huntcore/...`, so item icons, held weapons, rig parts, altar cores and the spawn crystal resolve instead of rendering as purple/black missing-texture cubes.
- `pack.mcmeta` now accepts resource formats 46-104 (`26.3` = 97, `26.4.1` = 104). Previously the max was 97, so players on 26.4.1 had the pack rejected as incompatible and never applied.

## Phase 2 additions
- Complete netherite armor sets (guardian / priest / abyss) with per-piece worn equipment textures and matching Bedrock attachables.
- New boss-drop weapons `guardian_warhammer` (CMD 7118) and `abyss_reaper` (CMD 7119) on `netherite_axe`.
- Every custom weapon now maps to its real netherite base (`netherite_sword`, `netherite_axe`); `priest_staff` and `abyss_scythe` remain on `netherite_sword`.

## 26.3 item model fix
Item models use the 1.21.4+ item model definitions (`assets/minecraft/items/*.json` with `range_dispatch` on `minecraft:custom_model_data`) instead of the removed `overrides` field in `models/item/*.json`.

## Worn armor layer fix (26.3 / 26.4.1)
- Equipment assets (ssets/huntcore/equipment/*.json) referenced their textures as huntcore:entity/equipment/humanoid/<name>. The game resolves an equipment-asset texture id relative to `textures/entity/equipment/<layer>/` (vanilla uses `minecraft:gold`, not `minecraft:entity/equipment/humanoid/gold`), so the worn layers resolved to a doubled path and rendered as missing textures on the player model while the inventory icon looked fine. All 12 assets now use short ids (`huntcore:guardian`, `huntcore:guardian_leggings` / `huntcore:abyss` under `humanoid_leggings`, ...).
- Bedrock attachables were unaffected (separate textures under `textures/equipment`).
