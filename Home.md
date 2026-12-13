# Hardware Keys lab guide

[Delivery board](https://github.com/users/cortezbuilds/projects/2/views/2) · [Required checks](https://github.com/cortezbuilds/hardware-keys/milestone/1) · [Extensions](https://github.com/cortezbuilds/hardware-keys/milestone/2)

The first question is whether an ESP32-S3 can complete everyday OpenPGP operations through standard Linux smart-card software after a clean install. Treat every capability below as unverified until its issue carries test evidence.

## Reproduce the baseline

The serial adapter carries boot output. Native USB carries CCID and WebCCID. On the original image, standard GetSlotStatus timed out after three seconds while WebCCID returned a valid reply. [Upstream report](https://github.com/polhenarejos/pico-openpgp/issues/57) and [SDK fix](https://github.com/polhenarejos/pico-keys-sdk/pull/43).

## Run the required checks

1. Establish an isolated test environment before [M01](https://github.com/cortezbuilds/hardware-keys/issues/1). Pin both repositories and verify the SDK includes 44f657c. Confirm the target and protection state before writing. Erasing flash preserves eFuses. First boot may initialize empty blocks permanently.
2. Install only on a designated disposable board. Check enumeration, then [repeat standard CCID ten times](https://github.com/cortezbuilds/hardware-keys/issues/6). Release direct USB access before PC/SC discovery.
3. Check GnuPG, retries and disposable credentials. Verify signing, decryption and SSH authentication, then check removal and a complete power cycle. Both cables can supply power.
4. Stop at the first failure. Record expected and actual results, revisions and sanitized diagnostics. Confirm the host identity stayed isolated.

## Extend the working baseline

Take one N issue per iteration. Begin with Git signing and a read-only health report. Add a desktop interface over the same backend. Test PIV and PKCS#11 independently. Reserve FIDO experiments for a second board. Combined firmware requires evidence of interoperability, licensing and isolation.

## Contribute safely

Use signed commits and a pull request linked to the issue. Keep PINs, unique identifiers, raw dumps and credentials out of public reports. [Report vulnerabilities privately](https://github.com/cortezbuilds/hardware-keys/security/advisories/new).