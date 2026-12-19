# Modern64: Super Mario 64

A native port of Super Mario 64 for the **Modern64** mini console, a Raspberry
Pi based N64 "mini" with a frontend for playing recompiled N64 games. It also
builds as a regular desktop PC port.

The game code is statically recompiled from the N64 binary with
[N64Recomp](https://github.com/N64Recomp/N64Recomp). It runs on
[N64ModernRuntime](https://github.com/N64Recomp/N64ModernRuntime) and is
rendered with [RT64](https://github.com/rt64/rt64). Symbols and function
boundaries come from the [SM64 decompilation](https://github.com/n64decomp/sm64).

> **Bring your own ROM.** This repository contains no game assets or ROM data.
> You need a legally obtained copy of Super Mario 64 (US, `.z64`).

## Repository layout

| Path                   | What it is                                                          |
| ---------------------- | ------------------------------------------------------------------- |
| `decomp/`              | The SM64 decompilation (upstream `n64decomp/sm64`, history kept). Builds the ELF that drives recompilation. |
| `lib/N64ModernRuntime` | Submodule: runtime for recompiled code (`librecomp`, `ultramodern`). |
| `lib/N64ModernRuntime/N64Recomp` | Nested submodule: the recompiler (`N64Recomp`, `RSPRecomp`). Pinned by the runtime so generated code always matches it. |
| `lib/rt64`             | Submodule: RT64 renderer.                                            |

Port sources, the recompiler config and build files will be added at the top
level as the port takes shape.

## Getting started

```sh
git clone --recursive https://github.com/modern64/sm64.git
# or, in an existing clone:
git submodule update --init --recursive
```

### Building the decomp

See [`decomp/README.md`](decomp/README.md). In short, put your ROM at
`decomp/baserom.us.z64` and run `make` from `decomp/`.

## License

The decompilation in `decomp/` is under its own license; see
[`decomp/LICENSE.md`](decomp/LICENSE.md). Each submodule is under its own
license.
