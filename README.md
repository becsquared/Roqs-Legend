# Roqs Legend

A 5v5 arena battle game (MOBA) in a single HTML page. It runs fully offline as an installable web app.

## Play

**Live game:** https://roqslegend.vercel.app/. Open it once, then install it to play offline.

- **On your computer:** open `index.html` in a browser. It works straight from the file.
- **Install it to play offline:** serve this folder over http(s), for example with `python3 -m http.server` or GitHub Pages. Open it once, then use **⬇ Install** in the menu or your browser's "Add to Home Screen". The service worker (`sw.js`) caches everything, so it keeps working with no connection.

## What's in it

- **10 original heroes** in 6 roles (Tank, Fighter, Assassin, Mage, Marksman, Support). Each has 2 skills and an ultimate that unlocks at level 4.
- **4 modes:** Classic 5v5 (3 lanes and jungle), Brawl (one lane, fast), Duel 1v1 and Practice.
- **Bot allies and enemies** on Easy, Normal or Hard. They farm their lanes, jungle, gank, retreat, recall, buy items, use battle spells, contest the Titan and follow your quick-chat orders.
- **Map:** towers that have to fall in order, protection when no minions are nearby, minion waves with siege units, fountains, bushes you can hide in, and a jungle with buff monsters, the Wyrm and the Titan.
- **20 items**, 7 battle spells, 6 emblems, an auto-buy option and a recommended build for each role.
- **Progress:** account levels, Battle Points (BP) to unlock heroes and skins, daily quests, achievements, match history, hero mastery, MVP and match ratings. You can also export and import your save.
- **Controls** for touch (joystick and drag-to-aim skills) and for keyboard and mouse. See **How to Play** in the game.

Everything is saved in the browser's local storage on your device.
