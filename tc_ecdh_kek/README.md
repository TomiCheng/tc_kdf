# tc_ecdh_kek

[![crates.io](https://img.shields.io/crates/v/tc_ecdh_kek.svg)](https://crates.io/crates/tc_ecdh_kek)
[![docs.rs](https://docs.rs/tc_ecdh_kek/badge.svg)](https://docs.rs/tc_ecdh_kek)
[![CI](https://github.com/TomiCheng/tc_kdf/actions/workflows/ci.yml/badge.svg)](https://github.com/TomiCheng/tc_kdf/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](#license)
![rustc](https://img.shields.io/badge/rustc-1.85+-blue.svg)

The RFC 5753 key-encryption key derivation for ECDH in CMS, after Bouncy
Castle's `ECDHKekGenerator`: KDF2 over the shared secret, with the DER
`ECC-CMS-SharedInfo` naming the key-wrap algorithm, the sender's UKM and the
KEK length. Also an agreement that runs ECDH, ECDHC or ECMQV and this
derivation in one step. Needs `std`, no `unsafe`, Rust 1.85 or later.

## Types

- `EcdhKek` — the RFC 5753 derivation, Bouncy Castle's `ECDHKekGenerator`.
- `RawUkmKek` — the non-conformant variant with the UKM as the shared info, for reading old messages only.
- `AgreementWithKdf` — an agreement and the derivation in one step, Bouncy Castle's `ECDHWithKdfBasicAgreement` and its siblings.
- `EcdhKekParamsRef`, `EcdhKekParamsOwned` — the wrap algorithm, KEK length, secret and UKM, borrowed or owned.
- `UkmParamsRef`, `UkmParamsOwned` — the agreement's parameters and the UKM, Bouncy Castle's `ParametersWithUkm`.
- `AgreementWithKdfError` — what the agreement with a KDF turns down.

## Traits

- `EcdhKekParams` — the parameters of the derivation.
- `UkmParams` — the parameters of the agreement with a KDF.

## Features

None.

## Usage

```rust
use tc_ecdh_kek::{EcdhKek, EcdhKekParamsRef};
use tc_kdf::{Kdf, KdfInit};

let mut kek = EcdhKek::new(Sha256Digest::new());
kek.init(&EcdhKekParamsRef::with_extra_info(&aes256_wrap, 256, &secret, &ukm))?;
let mut key = [0u8; 32]; // the key-wrap algorithm's key, 256 bits
kek.generate_bytes(&mut key)?;
```

## Security

The secret is copied into KDF2 at `init` and wiped when replaced and on drop;
`EcdhKekParamsOwned` wipes its secret and UKM on drop. The derivation is
constant time in the secret as far as the digest is. Nothing checks that the
KEK length matches the wrap algorithm, and the wrap algorithm must match the
sender's encoding exactly. Use `RawUkmKek` only to read messages from senders
that did not follow RFC 5753, never to send.

## License

Licensed under either the [MIT license](LICENSE-MIT) or the
[Apache License, Version 2.0](LICENSE-APACHE), at your option.
