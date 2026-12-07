# Zalo Tweaks Patches

Ad-free, privacy, and UI decluttering patches for Zalo (`com.zing.zalo`), built for use with Morphe.

- **Supported targets:** Zalo `26.11.02` (`261102901`) and `26.11.01` (`261101901`) (`XAPK`/`APKM`, `arm64-v8a`) — all 8 patches use version-safe structural/string fingerprints.
- **License:** [GPL-3.0](LICENSE)

## Add Patch Source

Add this repository URL to Morphe Manager or build locally:

```text
https://github.com/segfawlt/morphe-patches-zalo
```

## Patches

<!-- PATCHES_START -->
<!-- Generated patch summary block; see below for Standalone vs Companion usage. -->

| Patch | Default | Purpose |
| --- | --- | --- |
| `Bypass native signature check` | On | Scans `libnative_utils.so` (AArch64) to neutralize native signature verification and `System.exit` tamper exit. |
| `Zalo Tweaks settings` | On | Injects a bilingual (Vietnamese/English) settings menu anchored near Privacy inside Zalo Settings. |
| `Remove ads and telemetry` | On | Disables ad loaders, Crashlytics/analytics/QoS sinks, sponsored feed items, and blackholes 45+ ad/telemetry URLs. |
| `Hide my Seen status` | On | Blocks outgoing read receipts for 1-on-1 and group chats while keeping pending state intact (guarding `TouchListView.dispatchDraw`, direct seen ACKs, delivery-ACK `seen` flags, and reaction seen packets) so toggling off marks "Đã xem" cleanly on re-open, with a quick eye toggle in the Messages top bar. |
| `Hide zStyle OA` | On | Hides the `zStyle` Official Account (`364948542`) from Messages with a live toggle. |
| `Hide Media Box & Business Box` | On | Allows hiding Media Box and Business Box in Messages with a live toggle. |
| `Hide bottom bar tabs` | On | Allows hiding Contacts, Discovery, and Timeline tabs in the bottom navigation bar. |
| `Hide Zalo Video and Newsfeed cards` | On | Disables the Zalo Video tab/auto-open and collapses suggested-OA and Newsfeed video cards. |

<!-- PATCHES_END -->

## Standalone vs Companion Mode

You can run this bundle **standalone** (all defaults checked) or **stacked as a companion** alongside [Nezumi-2711/morphe-patches](https://github.com/Nezumi-2711/morphe-patches) when both target the same Zalo version:

| Scenario | Patches to Keep Checked | Patches to Uncheck |
| --- | --- | --- |
| **Standalone (`26.11.01`–`26.11.02`)** | All 8 patches | None |
| **Companion with `Nezumi-2711`** | `Zalo Tweaks settings`, `Remove ads and telemetry`, `Hide zStyle OA`, `Hide bottom bar tabs`, `Hide Zalo Video and Newsfeed cards`, and optionally `Hide my Seen status` | `Bypass native signature check`, `Hide Media Box & Business Box` (and `Hide my Seen status` if using Nezumi's read-receipt patch instead) |

No patch depends on `Bypass native signature check`, so unchecking it for companion stacking works cleanly.

## Build & Local Patching

Build `patches-1.0.0.mpp` (requires JDK 17 for Gradle/AGP and `GITHUB_ACTOR` / `GITHUB_TOKEN` with `read:packages` for Morphe's GitHub Maven registry):

```bash
JAVA_HOME=/usr/lib/jvm/java-17-openjdk ./gradlew build generatePatchesList
```

Patch a stock Zalo `26.11.02` XAPK using Morphe Desktop:

```bash
java -jar morphe-desktop-all.jar patch \
  -p patches/build/libs/patches-1.0.0.mpp \
  --validate \
  -o zalo-patched.apk \
  Zalo_26.11.02.xapk
```

## Credits

Licensed under the GNU General Public License v3.0 ([LICENSE](LICENSE)).

- ELF64/AArch64 signer-failure byte-pattern scan, `itemPrivacy` Settings anchor, `SeenAck` delivery-ACK `seen` clamp idea, `MediaBox`/`BizBox` fingerprint pattern, and 6 Zalo Video ad-fetch/parser/Zinstant ad-route fingerprints adapted from [Nezumi-2711/morphe-patches](https://github.com/Nezumi-2711/morphe-patches) (`GPL-3.0`).
- Upstream template and `morphe-patcher` framework by MorpheApp ([NOTICE](NOTICE)).
