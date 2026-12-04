# Carnage3D import status

Carnage3D source, support files, and the upstream browser runtime (`web/carnage3D.js` and `web/carnage3D.wasm`) have been imported from https://github.com/codenamecpp/carnage3d.

The upstream MIT license is preserved in `CARNAGE3D-LICENSE`, and the original documentation remains in `CARNAGE3D-README.md`.

The upstream `web/carnage3D.data` package is deliberately excluded. Its generated file list contains GTA24 Demo data, including maps and audio. The browser shell shows that compatible GTA1 game data must be provided before the game can run.