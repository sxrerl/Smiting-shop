# Smithly

Smithly is an idle blacksmith game: mine ore in nine mine areas, smelt alloys, forge items that roll a rarity from Common to Divine, show them in your gallery and sell them to customers, collectors, the market or at auction. A story in twelve chapters leads into the valley around the shop: heroes who go on quests with the gear you made, nine guardians in the mine, companions that hatch from eggs, smithing contests and eight great works. Rebirths give embers, and every ember is a point for the Ember Tree, a big passive tree with 304 nodes, keystones, masteries and fate stars.

Play: https://sxrerl.github.io/Smiting-shop/

## Notes for changing the game

- Everything lives in `index.html`: the markup and styles of each screen come first, then one script.
- The script is ordered: data and rules, art and portraits (`bust()`), effects, music (made up live, one mood per place), actions (customers, smelting, mining), forging and apprentices, gallery, market, treasure and charms, goals/events/talents, the Ember Tree, settings and blessings, story and strange visitors, the valley (heroes, quests, map), guardians, companions, great works/contests/origins, menu (title, settings, saves, achievements, statistics, guide), festivals, rendering, then the loop, taps, saving and the save upgrade.
- All bonuses come together in `treeCalc()`: the Ember Tree plus every function in `BONUS` (companions, cores, great works, origins, blessings, leagues, achievements, festivals). They are read with `tv()`, `tp()` and `tk()`. The names of the bonuses are in `TS`.
- Settings are in `S.set` and read with `cfg()`. The defaults are in `SETD`.
- Saves are kept in `localStorage` under `smithly-v1` (save version `v:8`). `loadState()` upgrades older saves. Before an upgrade the old save is copied: `smithly-backup-v5` (before v6), `smithly-backup-v6` (before v7), `smithly-backup-v7` (before v8). `smithly-backups` holds the last five saves: one per day, and one before every big change. Players can load all of them under Settings.
- The Ember Tree (version 9) is drawn on one canvas, only the part you can see: 8 branches with 48 skills each (`TREG`, `buildTree()`, `tPaint()`). Every skill has exactly one way back to the heart. `S.tree.v` is 2; older trees are cleared and all points come back (the old save is kept as `smithly-backup-v8`). After the first master skill the heart can be levelled without end (`S.tree.h`, `treeHeart()`).
- Info pop-ups: hold a finger on something, or tap it if it is not a button. An element gets one with `data-tip="kind:id"` (texts in `TIPS`), known buttons get one from `ACTTIP`.
