# Changelog

All notable changes to `tc_dh_kek` are documented in this file.

## 0.1.0 - 2026-12-09

Initial release.

### Added

- `DhKek`, Bouncy Castle's `DHKekGenerator`: block `i` is
  `Hash(ZZ || DER(OtherInfo))` of RFC 2631, with `i` as the counter in
  `KeySpecificInfo`.
- `DhKekParams`, Bouncy Castle's `DHKdfParameters`, with `DhKekParamsRef` and
  `DhKekParamsOwned`.
- `DhKekError`, `#[non_exhaustive]`.

### Compatibility

- Requires Rust 1.85 or later and uses Rust edition 2024.
- Needs `std`, through `tc_asn1`, and contains no `unsafe` code.
- Constant time in ZZ as far as the digest is; the output length is public.
- `init` refuses an empty ZZ, and a partyAInfo that is present but not 512
  bits, as RFC 2631 requires; Bouncy Castle checks neither.
- `generate_bytes` fails, rather than panicking, for a digest without a fixed,
  nonzero output size and for more output than the 32-bit counter allows.
- The outputs match the RFC 2631 §2.1.6 examples, as Bouncy Castle's
  `DHKekGeneratorTest` checks them.
