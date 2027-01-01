# SKYTEAMVPN

Repository for the SKYTEAMVPN source release.

## Release status — v2.14.7

- Source package: `SKYTEAMVPN-v2.14.7-source.zip`
- Source files: 83
- Source ZIP SHA-256: `020aa14bdcfb2c6e043a36349c6d2637657ace3d5699b33fd2ccee778e121567`
- Validation recorded in the release manifest:
  - Python: 13/13 suites passed
  - EasyRSA configuration tests: 9/9 passed
  - Rust: 27/27 tests passed
  - Rust formatting, Clippy, release build, Python compileall and shell syntax: PASS

## Operational safety status

This source release has **not** been installed on the production server.

- Production panel and agent remain on v2.14.6.
- No production deployment or database change is part of this publication.
- The production CA has not been created by this release.
- OpenVPN has not been enabled by this release.
- Public end-to-end VPN connectivity was not tested.

See `RELEASE_INFO_FA.txt`, `CHANGELOG.md` and `docs/RELEASE_MANIFEST_2_14_7_FA.md` in the source archive for details.
