# NEXOR Gime — 3D Adventure

A Persian browser-based third-person 3D adventure prototype built with Three.js.

## Gameplay
- Choose one of three characters
- Walk and jump around a generated 3D arena
- Collect all 8 glowing crystals
- Reach the blue portal to complete the stage
- Keyboard controls and touch buttons for phones
- GLB model loading with fallback character if an asset is missing

## Character model assets
The game loads these exact files from the `assets/` directory:
- `assets/black-ninja-character.glb`
- `assets/crawling-zombie.glb`
- `assets/mint-animated-black-ninja-character.glb`

The original ZIP supplied for this project contains all three models. They still need to be uploaded as binary files into `assets/` in this repository; the GitHub text-file connector cannot directly transfer ZIP/GLB binary attachments. Once uploaded, the character selector will load them automatically.

## Controls
- Desktop: WASD or arrow keys to move; Space to jump
- Mobile: on-screen direction pad and jump button

## Publish
Enable GitHub Pages with the GitHub Actions workflow in `.github/workflows/pages.yml`. Project URL format: `https://nexorpanel-del.github.io/NEXOR-/`.

This is a playable prototype stage; it is not multiplayer yet.