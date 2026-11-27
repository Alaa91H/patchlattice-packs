# PatchLattice runtime packs

This repository is the public, read-only runtime-pack feed for the **private** PatchLattice engine.

- `index.json` is what the engine downloads from
  `https://raw.githubusercontent.com/Alaa91H/patchlattice-packs/main/index.json`.
- Each release asset is a signed `.plx` pack. The engine verifies the ECDSA P-256 signature and
  SHA-256 before loading any code.
- The engine code, signing key and private repository are not published here.

## Current packs

### `legacy-0.0.1.plx`

Runtime ports for the 15 applications that used to be built into the old module. The catalog marks
Morphe patches as `Runtime available` only when a runtime port exists; everything else is
`Port required`. A Morphe `.mpp` file is a build-time patcher and is not loadable at runtime.

Download: see the `v0.0.1` release.

## Security

Only packs signed by the PatchLattice project key are accepted. Replacing a dex, the manifest or the
signature causes verification to fail. The engine never executes an unsigned pack.
