## Build information

| Component | Value |
| --- | --- |
| Module | openlist-runsv |
| Channel | prerelease |
| Module version | 4.2.11-beta.20261128 |
| OpenList upstream | [beta](https://github.com/OpenListTeam/OpenList/releases/tag/beta) |
| Upstream build time | 2026-11-28T04:27:21Z |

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
a69d6a4e39056035236c87bcfd55d38a318309e756ceb16868a378e345e5240e  openlist-runsv-4.2.11-beta.20261128-nomount-arm64-v8a.zip
079e916d74ed2e1a726883e4f5e12e43656319c3d63305b2e998979f18cd3f53  openlist-runsv-4.2.11-beta.20261128-nomount-armeabi-v7a.zip
a597d7d64bed874ae2bbd4dddd656abc5731fa493156760c2ea77cc9b909369d  openlist-runsv-4.2.11-beta.20261128-nomount-x86_64.zip
8f8d7dbe502a48215e68805e1c7b2d62206d487e241baa2aad68cda20bf1fc57  openlist-runsv-4.2.11-beta.20261128-nomount-x86.zip
c37cf77e27425c1cffd53b0e2a8a65d574f53a949802ae54bcdfd0f29f01c2ee  openlist-runsv-4.2.11-beta.20261128-mount-arm64-v8a.zip
34fa9193fc62b065cc650ffadb8371f447f77a38ed200934a52326ceac52f50c  openlist-runsv-4.2.11-beta.20261128-mount-armeabi-v7a.zip
0d71799a26c6cdce9085b70b77cccaeccb23ba64209a7704bbff2ea3f0993906  openlist-runsv-4.2.11-beta.20261128-mount-x86_64.zip
7c25d7e4603976064dbd93bd260bc20dbba0bd99f4c0c363ec216939b1894585  openlist-runsv-4.2.11-beta.20261128-mount-x86.zip
```
