# LISERDI Presence — public releases

This repository contains the compact Windows x64 application releases and the remotely maintained AION 2 coupon data feed for LISERDI Presence.

The application source code is published in [LISERDI-Presence](https://github.com/liserdi/LISERDI-Presence).

## Download and install

1. Install **.NET 10 Desktop Runtime x64** from the [official Microsoft download page](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). Choose **.NET Desktop Runtime** for Windows x64. The base .NET Runtime alone is not sufficient for this WPF application.
2. Install [Npcap](https://npcap.com/#download) separately.
3. Download the latest **LISERDI-Presence-Net10.exe** from the [Releases](https://github.com/liserdi/LISERDI-Presence-Releases/releases) page.
4. Run the application. The executable is approximately 1 MB; .NET is installed once and is not bundled into each update.

## Release contents

Each new release contains:

- `LISERDI-Presence-Net10.exe` — compact framework-dependent Windows x64 application.
- `SHA256SUMS.txt` — SHA-256 checksum for the executable.

Older releases may still contain the retired self-contained executable. New releases publish only the compact .NET 10 version.

## Coupon data feed

The app reads [data/aion2-coupons.json](data/aion2-coupons.json) for confirmed active AION 2 Global coupons. This data file can be updated independently of application releases.

No source code, secrets, user settings, game traffic, or personal data are published here.
