# Smithly

Smithly is an idle blacksmith game: mine ore in nine mine areas, smelt alloys, forge items that roll a rarity from Common to Divine, show them in your gallery and sell them to customers, collectors, the market or at auction. Rebirths give embers, and every ember is a point for the Ember Tree, a big passive tree with 304 nodes, keystones, masteries and fate stars.

Play: https://sxrerl.github.io/Smiting-shop/

## Notes for changing the game

- Everything lives in `index.html`: the markup and styles of each tab come first, then one script.
- The script is ordered: data and rules, art, effects, actions (customers, smelting, mining), forging and apprentices, gallery, market, treasure and charms, goals/events/talents, the Ember Tree (its regions and nodes are built by `buildTree()` from the `TREG` table; bonuses are read with `tv()`, `tp()` and `tk()`), rendering, then the loop, taps, saving and the save upgrade in `start()`.
- Saves are kept in `localStorage` under `smithly-v1` (save version `v:7`). Older saves are upgraded in `start()`; before the first upgrade to v6 the old save is copied to `smithly-backup-v5`, and before the upgrade to v7 (legacy perks became the Ember Tree) to `smithly-backup-v6`.
