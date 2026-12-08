> **Upstream mirror — do not modify.**
>
> This repository is a read-only mirror of [`MystenLabs/anemo`](https://github.com/MystenLabs/anemo).
> `rtd` consumes it through a pinned `rev` in its `Cargo.toml`, so any commit made here would
> silently diverge from upstream and break reproducibility.
>
> The crate names (`anemo`) are third-party identifiers and are **not** part of the LinkU
> brand: they must not be renamed to `rtd-*`. Branding applies only to the chain itself.
>
> To pick up upstream changes, bump the `rev` in `rtd` instead of patching this mirror.

# anemo

[![Documentation (main)](https://img.shields.io/badge/docs-master-59f)](https://MystenLabs.github.io/anemo/anemo)
[![License](https://img.shields.io/badge/license-Apache-green.svg)](LICENSE-APACHE)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE-MIT)

A Peer-to-Peer networking library built on top of QUIC.

## License

This project is available under the terms of either the [Apache 2.0
license](LICENSE-APACHE) or the [MIT license](LICENSE-MIT).
