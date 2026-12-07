# STEM GameLab

Static HTML/CSS/JS prototype for GitHub Pages. No dependencies.

## Test locally
From this folder: `python3 -m http.server 8000` then open `http://localhost:8000`. Direct file opening does not support JSON fetch reliably.

## Add a game
1. Copy `games/_template/` to `games/my-game/` (lowercase letters, digits, hyphens).
2. Replace `game.html` with the standalone game. Keep external assets relative to the game directory.
3. Edit `metadata.json`. Optional: place `thumbnail.webp` next to it and add `"thumbnail": "thumbnail.webp"` to metadata.
4. Add `"my-game"` to the array in `games/index.json`. Keep valid JSON.
5. Test `games.html` and `play.html?id=my-game`, then commit.

The embedded player sandboxes scripts without same-origin access. Games needing storage or external asset fetches may require adaptation; use trusted standalone games only.

## Publish
Upload the contents of this folder to the repository root. In Settings > Pages, choose Deploy from a branch, main, / (root). Use relative paths.

## Status
Two newly generated illustrative demos, not original games. Final prompt, official logos, bibliography and reviewed research materials are pending. STEM GameLab is a proposed platform name. Verify institutional branding and licences before public release.
