# Changelog

All notable changes to `tc_ecdh_kek` are documented in this file.

## 0.1.0 - Unreleased

Initial release.

### Added

- `EcdhKek`, Bouncy Castle's `ECDHKekGenerator`: KDF2 over the shared secret
  with the DER `ECC-CMS-SharedInfo` of RFC 5753 as its shared info.
- `RawUkmKek`, Bouncy Castle's internal `RawUkmKekGenerator`: KDF2 with the
  UKM itself as the shared info, for reading messages from senders that did
  this, among them bc-java 1.53 to 1.86 for 1-Pass ECMQV.
- `EcdhKekParams`, Bouncy Castle's `DHKdfParameters`, with
  `EcdhKekParamsRef` and `EcdhKekParamsOwned`.
- `AgreementWithKdf` and `AgreementWithKdfError`, Bouncy Castle's
  `ECDHWithKdfBasicAgreement`, `ECDHCWithKdfBasicAgreement` and
  `ECMqvWithKdfBasicAgreement` as one generic over the agreement.
- `UkmParams`, Bouncy Castle's `ParametersWithUkm`, with `UkmParamsRef` and
  `UkmParamsOwned`.

### Compatibility

- Requires Rust 1.85 or later and uses Rust edition 2024.
- Needs `std`, through `tc_asn1`, and contains no `unsafe` code.
- Constant time in the secret as far as the digest and the agreement
  underneath are; the output length is public.
- `AgreementWithKdf` takes the KEK length from the caller, where Bouncy
  Castle looks it up from the wrap algorithm, and keeps the key at its full
  length, where Bouncy Castle returns it as an integer that drops leading
  zeros.
