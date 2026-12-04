# GTA1 WASM

Standalone browser project for a GTA1-compatible open-source reimplementation, based on [Carnage3D](https://github.com/codenamecpp/carnage3d).

## Scope

- Browser/WASM delivery through Cloudflare Pages
- Original GTA1 game data is not included
- Users must provide game data they are legally entitled to use
- The upstream Carnage3D MIT license and attribution are preserved

## Planned deployment

- Pages project: `gta1-wasm`
- Production branch: `main`
- Planned domain: https://grand-theft-auto-i.uran1um.dpdns.org

## Development

The first milestone is to package the upstream WebAssembly build and add a local game-data loading flow without publishing copyrighted game assets.
