## Build information

| Component | Value |
| --- | --- |
| Module | openlist-runsv |
| Channel | prerelease |
| Module version | 4.2.11-beta.20261220 |
| OpenList upstream | [beta](https://github.com/OpenListTeam/OpenList/releases/tag/beta) |
| Upstream build time | 2026-12-20T16:05:47Z |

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
598634b148710283ed83cd22f5ae114d733fcf06d85e01b77a3ad60dac2b97c5  openlist-runsv-4.2.11-beta.20261220-nomount-arm64-v8a.zip
f05b20296a3b7f0b2792e6afea5556d15b5893facb5f4a9cd44b09ae58ce9a51  openlist-runsv-4.2.11-beta.20261220-nomount-armeabi-v7a.zip
bd27989908a43d5f9f1721306bb2fde04c3ae60cd6c0c8829dc35b960801bc58  openlist-runsv-4.2.11-beta.20261220-nomount-x86_64.zip
7d9b0c1dc6f0621f91ba689f4deeaea7ec8fcafd057cb902374bf3756e11982c  openlist-runsv-4.2.11-beta.20261220-nomount-x86.zip
c2d4e792dbcd23e51d5f812ceb6129cc1662610f145edfa94d48261284e44516  openlist-runsv-4.2.11-beta.20261220-mount-arm64-v8a.zip
85de216d029bfaad17881ecff93d0e242dcb05a8c1d6c1d243697f4ce045b6c8  openlist-runsv-4.2.11-beta.20261220-mount-armeabi-v7a.zip
170bf3a568e704bd9ad57016caed01924b2805ddef23a2b79a8a3de6a992fab2  openlist-runsv-4.2.11-beta.20261220-mount-x86_64.zip
00069d2199cf4f1942b088bb06daa7d7dcb7763518decc6ebcfacbf655fb2ac0  openlist-runsv-4.2.11-beta.20261220-mount-x86.zip
```
