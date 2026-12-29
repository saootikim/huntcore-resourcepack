# HuntCore Resource Pack

Java Edition resource pack (pack_format 97, Minecraft 26.3) for the HuntCore server.

- `HuntCore_ResourcePack.zip` - custom gear (19 items, CMD 7101-7119), boss/mob rig parts (7201-7216), altar cores & spawn crystal (7217-7220), 12 worn armor equipment layers, Bedrock companion content.
- SHA1: `bd89ffb201c875e6dd6a186e8fe84954f502d6d9`

Direct URL: https://raw.githubusercontent.com/saootikim/huntcore-resourcepack/main/HuntCore_ResourcePack.zip

## Phase 2 additions
- Complete netherite armor sets (guardian / priest / abyss) with per-piece worn equipment textures and matching Bedrock attachables.
- New boss-drop weapons `guardian_warhammer` (CMD 7118) and `abyss_reaper` (CMD 7119) on `netherite_axe`.
- Every custom weapon now maps to its real netherite base (`netherite_sword`, `netherite_axe`); `priest_staff` and `abyss_scythe` remain on `netherite_sword`.

## 26.3 item model fix
Item models use the 1.21.4+ item model definitions (`assets/minecraft/items/*.json` with `range_dispatch` on `minecraft:custom_model_data`) instead of the removed `overrides` field in `models/item/*.json`.
