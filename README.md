# LISERDI Presence — public releases

This repository contains published Windows x64 binaries and the remotely maintained AION 2 coupon data feed for LISERDI Presence.

The application source code is published in [LISERDI-Presence](https://github.com/liserdi/LISERDI-Presence).

## Download

Download the latest `LISERDI-Presence.exe` from the [Releases](https://github.com/liserdi/LISERDI-Presence-Releases/releases) page.

- Windows x64, self-contained executable.
- Npcap is a separate prerequisite and is not bundled.
- Verify the SHA-256 value shown on each release or in `SHA256SUMS.txt`.
- The application checks this repository's latest release metadata and verifies the downloaded executable's SHA-256 digest before offering installation.
- Updates are installed only after the user selects **Restart and update**.

## Coupon data feed

The app reads [data/aion2-coupons.json](data/aion2-coupons.json) for confirmed active AION 2 Global coupons. This data file can be updated independently of application releases.

## Release contents

Each release contains:

- `LISERDI-Presence.exe` — self-contained application; no separate .NET runtime is required.
- `LISERDI-Presence-Net10.exe` — smaller build for systems with .NET 10 Desktop Runtime installed.
- `SHA256SUMS.txt` — SHA-256 checksums for the release executables.

No source code, secrets, user settings, game traffic, or personal data are published here.
