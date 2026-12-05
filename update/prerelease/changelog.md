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
060deda56d588f409d46b7c94a953a9c5d687b6513a8b1206a320a99759ffba2  openlist-runsv-4.2.11-beta.20261128-nomount-arm64-v8a.zip
252fae42cd970a233401d059f6b4c8e7884a4098d3edfcef12d8c008384f3a97  openlist-runsv-4.2.11-beta.20261128-nomount-armeabi-v7a.zip
cd514f8af8e8ca671a3efc8c9e0f8163c74834840ae8de1bc8fe40df0360d34e  openlist-runsv-4.2.11-beta.20261128-nomount-x86_64.zip
bdf72821a9c852c9fafb4a28f6432286b85135b185f4d45a6a80ad9ee52e1eca  openlist-runsv-4.2.11-beta.20261128-nomount-x86.zip
d82e797a23306a24104f3aad4639b8beaa021752b0296c9a27df1085a2237a73  openlist-runsv-4.2.11-beta.20261128-mount-arm64-v8a.zip
8dbb6d64c4c8e71e619b492a045868611e328399102e5bab1e8f3f9a71d10e5c  openlist-runsv-4.2.11-beta.20261128-mount-armeabi-v7a.zip
461ad42a82a13742f828d9bfd778327395fa19f651c58aed5aa2344e60806984  openlist-runsv-4.2.11-beta.20261128-mount-x86_64.zip
c64f7e69c81a187b9f07015970b066706d4aa837ca6bd9ea9ebbd1a44688538f  openlist-runsv-4.2.11-beta.20261128-mount-x86.zip
```
