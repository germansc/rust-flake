# rust-flake-template

A Nix flake template for Rust projects. Gets you a working dev shell with the
right toolchain, nothing more.

## Requirements

- Nix with flakes enabled

## Usage

```bash
mkdir my-project && cd my-project
nix flake init -t github:germansc/rust-flake
nix develop
```

The toolchain is defined in `rust-toolchain.toml`. Edit that file to change the
Rust version or add components — the flake picks it up from there, so that's the
only place you need to touch.

## What's included

- Rust stable (via `rust-toolchain.toml`)
- `rust-analyzer`, `clippy`, `rustfmt`, `rust-src`
- `pkg-config` and `openssl` for crates with native dependencies
- `RUST_BACKTRACE=1` set by default

## Updating

```bash
nix flake update
```

This bumps the Rust version to whatever stable is current. If you'd rather pin
to a specific release, fix the `channel` field in the `rust-toolchain.toml`.

