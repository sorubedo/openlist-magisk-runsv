## Build information

| Component | Value |
| --- | --- |
| Module | openlist-runsv |
| Channel | prerelease |
| Module version | 4.2.11-beta.20261224 |
| OpenList upstream | [beta](https://github.com/OpenListTeam/OpenList/releases/tag/beta) |
| Upstream build time | 2026-12-24T09:18:57Z |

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
c923ddfa7131e65461e60f3cd5b18d3f2dd3692922adf083b2a006c3522f0419  openlist-runsv-4.2.11-beta.20261224-nomount-arm64-v8a.zip
a1e8a2db4222a4220c6fc196aac8b3604acdc2cb23c43a2dba5431346b50a840  openlist-runsv-4.2.11-beta.20261224-nomount-armeabi-v7a.zip
de4fcc6ec7539078374a436dacbab5ed3a17687997946c1d12244d32f9dcaac1  openlist-runsv-4.2.11-beta.20261224-nomount-x86_64.zip
62496c7bd7fcd1d6f5c7448a05627984af39e9cac4db2f4cc494f70ea5b2c0d3  openlist-runsv-4.2.11-beta.20261224-nomount-x86.zip
8b9e86f7b067f626e3cc6c91c58433ef33888872a5cd11f65288f442ce9166e2  openlist-runsv-4.2.11-beta.20261224-mount-arm64-v8a.zip
f800ae5537e26c80db3a0fefafac88b9f78fb8494f9128a1f66d9753d4a79442  openlist-runsv-4.2.11-beta.20261224-mount-armeabi-v7a.zip
ef899817220049a040b6bcfed40cc74f076b1bd9180dbf5f85d08e52dd07076d  openlist-runsv-4.2.11-beta.20261224-mount-x86_64.zip
8adfe489cb39f9340df2c98bfa02f0eb46058dd67d60506867783c8014570a69  openlist-runsv-4.2.11-beta.20261224-mount-x86.zip
```
