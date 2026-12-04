# Carnage3D import status

The upstream Carnage3D repository was reviewed at:
https://github.com/codenamecpp/carnage3d

Included so far:
- Upstream README copied to `CARNAGE3D-README.md`
- Upstream MIT license copied to `CARNAGE3D-LICENSE`
- Upstream WebAssembly HTML shell copied to `web/carnage3D_wasm.html`
- The project homepage links to the WebAssembly shell

Not yet copied:
- Remaining Carnage3D C++ source, support data, `web/carnage3D.js`, and `web/carnage3D.wasm`. The connected GitHub interface can read these files but cannot transfer upstream Git blobs into this repository directly. The current local workspace is not a checkout of this repository.
- `web/carnage3D.data` is intentionally excluded. Upstream's generated loader metadata lists GTA24 DEMO files within this package, including map and game data. It must not be confused with neutral engine assets.

The WebAssembly HTML shell cannot run until its matching `carnage3D.js` and `carnage3D.wasm` files are imported. Running the upstream build also requires a suitable GTA1 data package.
