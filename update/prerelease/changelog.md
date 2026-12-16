## Build information

| Component | Value |
| --- | --- |
| Module | openlist-runsv |
| Channel | prerelease |
| Module version | 4.2.11-beta.20261208 |
| OpenList upstream | [beta](https://github.com/OpenListTeam/OpenList/releases/tag/beta) |
| Upstream build time | 2026-12-08T10:51:48Z |

The module version and versionCode are derived from the upstream OpenList release.
The pre-release is published under the upstream rolling `beta` tag, so the asset
URL stays the same while its contents move with `main`.

## Variants

| Variant | Core binary location | Runs as | Data folder | Update note |
| --- | --- | --- | --- | --- |
| nomount | service folder (`/data/adb/runsvdir/service/openlist/bin/openlist`) | root | `./data` | `sv restart` reloads the binary |
| mount | module `system/bin/openlist` mounted at `/system/bin/openlist` | shell + storage groups | `/storage/emulated/0/Android/openlist` | reboot to mount the new binary |

Use `mount` to run the core as a normal user; `/data/adb` is not readable
by normal users, only `/system/bin` is.

## ABI packages

| Asset suffix | Android / Magisk architecture |
| --- | --- |
| arm64-v8a | arm64 |
| armeabi-v7a | arm |
| x86_64 | x64 |
| x86 | x86 |

Each ZIP is one variant + one ABI only (assets are named `...-<variant>-<abi>.zip`). Download the asset matching the target device and the variant you want.

Requires [runsvdir-magisk](https://github.com/sorubedo/runsvdir-magisk) to be installed and rebooted first.

## SHA-256

```text
b3fb437cb3d06905df4066abb219535f10b2500757d5f7ac4b7e69e81363fe52  openlist-runsv-4.2.11-beta.20261208-nomount-arm64-v8a.zip
68bafd1bc0535d54ab2e5122330d17b8e400927581913007d736d1acac209770  openlist-runsv-4.2.11-beta.20261208-nomount-armeabi-v7a.zip
5d77883b2ffbf980542e677adaf9dabcec3f113a5fe6c1e59a08ae7b75ef3c6c  openlist-runsv-4.2.11-beta.20261208-nomount-x86_64.zip
62168c7340996ab30964caaf38cc1815ff168ed41fc7df4b9b3cd4c9a0529192  openlist-runsv-4.2.11-beta.20261208-nomount-x86.zip
f58dc0fda18a3eaa26cd6154bf1882b98a3c3a45876e2146b9a966da6f00e74b  openlist-runsv-4.2.11-beta.20261208-mount-arm64-v8a.zip
19969e491e377da8ebdc15ea3660fe1edaae91db6b2cf1440726246789c50174  openlist-runsv-4.2.11-beta.20261208-mount-armeabi-v7a.zip
78432edbc193659408e396b6acab6c434817056955e01323e6d613d203754990  openlist-runsv-4.2.11-beta.20261208-mount-x86_64.zip
e9e3bb5ab8cabf456d06bf942dbb0aed08916d0567853d7ad9da53b0dda1b301  openlist-runsv-4.2.11-beta.20261208-mount-x86.zip
```
