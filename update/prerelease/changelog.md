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
eb7fc71f1e6aa9e13bdfef0fdcee5937557a40e03bcf8b2eb3a7ff4e2ea0805e  openlist-runsv-4.2.11-beta.20261208-nomount-arm64-v8a.zip
c6848d7d697ec5bce267957eafbf13a6de762cd9335cfbadcf5f43c5f190e741  openlist-runsv-4.2.11-beta.20261208-nomount-armeabi-v7a.zip
3568911391aae1ccaea516fcd1c61bc8f1aa67d60a8767b706c19faeceeca810  openlist-runsv-4.2.11-beta.20261208-nomount-x86_64.zip
d3d5aa978f5be7ae56825e1dd035e1c207dfc31d6d805014368439f354f8ff1f  openlist-runsv-4.2.11-beta.20261208-nomount-x86.zip
0152ee9cb0d2b083f507d7548572b4ebfdd88313678c9f808e146d1ec871ee83  openlist-runsv-4.2.11-beta.20261208-mount-arm64-v8a.zip
160ff3025eef228881949eae1f3d917793a93e5cd9f17feb0aa2bf761eeebbf2  openlist-runsv-4.2.11-beta.20261208-mount-armeabi-v7a.zip
3333a69dc58742f6eaff4b8872bad8f6514d3cc05ce53da8d97c6baee805c799  openlist-runsv-4.2.11-beta.20261208-mount-x86_64.zip
d639ab1e1be8ceeff1213b69df95b557df66236226172c2c853c32bfc26874d9  openlist-runsv-4.2.11-beta.20261208-mount-x86.zip
```
