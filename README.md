# Smithly

Smithly is an idle blacksmith game: mine ore in nine mine areas, smelt alloys, forge items that roll a rarity from Common to Divine, show them in your gallery and sell them to customers, collectors, the market or at auction.

Play: https://sxrerl.github.io/Smiting-shop/

## Notes for changing the game

- Everything lives in `index.html`: the markup and styles of each tab come first, then one script.
- The script is ordered: data and rules, art, effects, actions (customers, smelting, mining), forging and apprentices, gallery, market, treasure and charms, goals/events/talents/legacy, rendering, then the loop, taps, saving and the save upgrade in `start()`.
- Saves are kept in `localStorage` under `smithly-v1` (save version `v:6`). Older saves are upgraded in `start()`; before the first upgrade to v6 the old save is copied to `smithly-backup-v5`.
