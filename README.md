# Remixed RPG

The scripting-heavy RPG overhaul mod for Remixed Pixel Dungeon: a six-stat
system (str/int/dex/vit/wis/luck), playable classes, smithing from mob-drop
materials (forge weapons/armor at the town blacksmith), bows with selectable
ammo, spells, a town with a TMX map, and 260+ lua scripts. Author:
MiniMongol (also on github.com/MiniMongol/RemixedRPG). Mirrored and
maintained here by NYRDS.

- **Distributed version:** v28 (zip `Remixed_RPG_v28.zip`); this repo is the
  zip **plus** local engine-compat fixes (see fix history)
- **Layout:** flattened — repo root IS the mod content root; the level
  registry lives at the content root as `Dungeon.json`
- **Engine requirement:** the repo's scripts require the kind-string
  entity/buff API (engine 1288, 32.4.beta.19+ line)

## Live-testing

```bash
bash ../../mod_compat_sweep.sh
TARGETS=Remixed_RPG bash /path/to/remixed-dungeon/tools/mod_levels_test.sh
```

## Directory structure

| Path | Role |
|---|---|
| `version.json` | mod manifest |
| `Dungeon.json` | level registry at content root: 62 levels — town hubs (`Town`, `Shop_Town`, `empty_interior`), dungeons, spider nests; per-level `treasury` rows resolve in `levelsDesc/` (`TownShopTreasury.json`, `SpidersTreasury.json`) |
| `levelsDesc/*.json` | floors + treasuries (`Treasury.json`, `CustomTreasury.json`, `TownShopTreasury.json`) |
| `Town_BlacksmithHouse.tmx` + `Blacksmith_shop{,.json}` | TMX town map + blacksmith interior |
| `initHeroesD.json` | custom playable classes for the New Game screen |
| `scripts/lib/` | the RPG core: `Functions.lua` (stat formulas, ammo/smithing item selection), `smithing.lua` (forge flow), `forged*Weapon/Armor.lua` (per-class forged gear base classes), `onehandWeapon.lua`, `twohandWeapon.lua`, `armor.lua`, `magicStaff.lua`, `AdditionalFunctions.lua` |
| `scripts/items/` | 54 item classes: weapons (`Sword`, `Claymore`, `Spear`, `Tonfa`, `Sai`, bows…), `materials/` (smithing materials dropped by mobs), consumables, pills |
| `scripts/buffs/` | 12+ stat/combat buffs (`RPGbuff`, `BoneArmorBuff`, `BloodMark`, `SpiderArmorBuff`…), `CustomBuffsList.lua` registry |
| `scripts/spells/` | `Stats.lua` (stat spells), `ThornsOfAgony`, `BoneArmor`… |
| `scripts/mobs/`, `scripts/npc/`, `scripts/actors/`, `scripts/objects/`, `scripts/traps/`, `scripts/userServices/`, `scripts/startup/` | the rest of the game logic; `scripts/Gun.lua`, `Stats.lua`, `item.lua` at scripts root are the mod's top-level entry classes |
| `mobsDesc/`, `mobs/` | 11 mob kinds (Dwemer bots, termites, candy mobs, BloodDragon, Sprout…) |
| `spritesDesc/` | 31 sprite descs incl. `Dwemers/`, `Termits/`, `Candys/` subdirs (textures resolve from bare-name sheets at root) |
| `levelObjects/` | mod-unique kinds only: `anvil`, `horn` (the engine's `candle.json`/`candle.png` duplicates that used to shadow it were removed 2026-12-20 — byte-identical to the engine's, pure drift risk) |
| `sound/`, `spellsIcons/`, `effects/`, `hero/`, `hero_modern/`, `items.png`, `rpgitems.png`, `items-1.png`, `tiles*.png` | art + audio (`items-1.png` is a live alternate item sheet referenced by descs) |
| `strings_en.json`, `strings_ru.json` | EN/RU strings, `[key, value]` per line |
| `pack.sh` | author's packing script |

## Engine integration notes

- Item selection dialogs (`Functions.selectAmmo` / `selectItemForSmithing`)
  wrap the lua closure with `luajava.newInstance(LuaWndBagListener,
  function(item, selector) ... end)` — the engine's `@LuaInterface` bridge
  class. **`luajava.createProxy` is gone on every platform** (2026-12-20
  ruling: no `java.lang.reflect.Proxy` under TeaVM, so it is not available on
  JVM builds either); mod_lint flags any `luajava.createProxy` as an error.
- `mobs/Draugr.png`, `mobs/Termit*.png` etc. textures flagged by the linter
  as "file not found" are generated-atlas names — not missing content.

## Fix history (local maintenance line)

- 2026-10-16: parked branch `parked-migration-e33ea8f` (createProxy →
  itemSelector) — superseded 2026-12-20 when createProxy was verified
  working; kept for reference, do not merge blindly.
- 2026-12-20: createProxy → `LuaWndBagListener` closure constructor (both
  `Functions.lua` call sites) — createProxy was retired engine-wide the same
  day.
- 2026-12-12/13: `WndInfoItem` stale bindClass dropped (engine r6b moved it
  to lua), `getElementCoef(nil)` neutral-coefs fix, kind-string buff parity
  (engine 1288 gate).
- 2026-12-20 QA round: removed byte-identical `levelObjects/candle.json/png`
  engine duplicates + the `RemixedInner` QA-scaffolding symlink (pointed at
  the engine repo's rundir). Boot gate PASS: 137 kinds, 0 ctor fails.

## Known quirks

- `scripts/lib/*.lua` and several item scripts use mixed tab/space
  indentation (author style; linter reports, never rewrites).
- `A0.lua` (zero-filled WIP material duplicate) was deleted from the repo in
  the 09-10 round but still ships in the v28 zip (dead, unreferenced).
