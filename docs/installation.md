# Installation

## Prerequisites

- **Blood toolchain (`v0.0.28`)**: native builds require **Clang 16+** (`$BLOOD_CC`); browser WASM builds require `wasm-ld`.
- **Git** to clone the repository.

## Install Blood

On macOS (arm64) or Linux (x86-64-v3 / arm64), install Blood from [anomalyco/blood](https://github.com/anomalyco/blood/releases):

```sh
curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## Clone and Verify

```sh
git clone https://github.com/opengeos/terrio-crs-blood.git
cd terrio-crs-blood

blood check
blood lint
blood test
```

All 43 unit and property tests run out of the box with zero external dependencies or network fetches.

## Build Native Binary

```sh
blood build terrio_crs.main -o terrio-crs
./terrio-crs --catalog-stats
```

## Build Browser WebAssembly Module

```sh
blood build terrio_crs_wasm --target wasm32-unknown-unknown --emit cdylib -o web/terrio_crs.wasm
```

## Build Docs Locally

To preview this documentation site locally with [Zensical](https://zensical.org/):

```sh
uv venv --python 3.12
uv pip install -r requirements_docs.txt
.venv/bin/zensical serve
```
