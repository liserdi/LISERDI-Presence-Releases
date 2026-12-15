# LISERDI Presence — public releases

This repository contains published Windows x64 binaries and the remotely maintained AION 2 coupon data feed for LISERDI Presence.

The application source code remains in the private repository [LISERDI-Voice](https://github.com/liserdi/LISERDI-Voice).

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

- `LISERDI-Presence.exe` — the application.
- `SHA256SUMS.txt` — checksum for the executable.

No source code, secrets, user settings, game traffic, or personal data are published here.
