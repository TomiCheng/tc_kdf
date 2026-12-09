# tc_dh_kek

[![crates.io](https://img.shields.io/crates/v/tc_dh_kek.svg)](https://crates.io/crates/tc_dh_kek)
[![docs.rs](https://docs.rs/tc_dh_kek/badge.svg)](https://docs.rs/tc_dh_kek)
[![CI](https://github.com/TomiCheng/tc_kdf/actions/workflows/ci.yml/badge.svg)](https://github.com/TomiCheng/tc_kdf/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](#license)
![rustc](https://img.shields.io/badge/rustc-1.85+-blue.svg)

The RFC 2631 (X9.42) key-encryption key derivation for Diffie-Hellman in CMS,
after Bouncy Castle's `DHKekGenerator`: each block hashes the shared secret ZZ
with the DER `OtherInfo` naming the key-wrap algorithm, the block counter, the
optional partyAInfo and the KEK length. Needs `std`, no `unsafe`, Rust 1.85 or
later.

## Types

- `DhKek` — the RFC 2631 derivation, Bouncy Castle's `DHKekGenerator`.
- `DhKekParamsRef`, `DhKekParamsOwned` — the wrap algorithm, KEK length, ZZ and partyAInfo, borrowed or owned.
- `DhKekError` — what the derivation turns down.

## Traits

- `DhKekParams` — the parameters of the derivation, Bouncy Castle's `DHKdfParameters`.

## Features

None.

## Usage

```rust
use tc_dh_kek::{DhKek, DhKekParamsRef};
use tc_kdf::{Kdf, KdfInit};

let mut kek = DhKek::new(Sha256Digest::new());
kek.init(&DhKekParamsRef::new(&aes256_wrap, 256, &zz))?;
let mut key = [0u8; 32]; // the key-wrap algorithm's key, 256 bits
kek.generate_bytes(&mut key)?;
```

## Security

ZZ and partyAInfo are copied at `init` and wiped when replaced and on drop;
`DhKekParamsOwned` wipes them on drop. The derivation is constant time in ZZ
as far as the digest is. Nothing checks that the KEK length matches the wrap
algorithm.

## License

Licensed under either the [MIT license](LICENSE-MIT) or the
[Apache License, Version 2.0](LICENSE-APACHE), at your option.
