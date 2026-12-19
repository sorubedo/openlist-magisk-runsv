## Build information

| Component | Value |
| --- | --- |
| Module | openlist-runsv |
| Channel | prerelease |
| Module version | 4.2.11-beta.20261218 |
| OpenList upstream | [beta](https://github.com/OpenListTeam/OpenList/releases/tag/beta) |
| Upstream build time | 2026-12-18T15:33:49Z |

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
8c777a56e488ccb44c8181f66a6ff5b79e0c2c65cde8b67184ae6c019df46726  openlist-runsv-4.2.11-beta.20261218-nomount-arm64-v8a.zip
44c8262d8e6ba3cfe2b69f5f07c9c8b8ca05ac5c6273767d2d4dfbe2cbdfc7d8  openlist-runsv-4.2.11-beta.20261218-nomount-armeabi-v7a.zip
8f67264a24b953380bf990c588f07d3e98a27bd41a8e4f343253f1158ab4e19a  openlist-runsv-4.2.11-beta.20261218-nomount-x86_64.zip
95be556a53ac30d31e5576a05b77963b2fbf089e89384ce0bb2672fd1dc4a076  openlist-runsv-4.2.11-beta.20261218-nomount-x86.zip
2da8e7fb279d62e908c85c6d852d448878de6e40e4f8fd7bc6c10e47ee618f1d  openlist-runsv-4.2.11-beta.20261218-mount-arm64-v8a.zip
9e746ed602423e419907d8ac8e6bc6d82560ea6f46b8c7e304173b6cd1bae7bf  openlist-runsv-4.2.11-beta.20261218-mount-armeabi-v7a.zip
9602e29c4e33f96a9d6d90507550bb3fcfe9dd8f2d729ee8c8095158da7dcc27  openlist-runsv-4.2.11-beta.20261218-mount-x86_64.zip
46aa429d848f0eb4e88b6aba39b23410f46d9e6811072d010bd596c9149553ca  openlist-runsv-4.2.11-beta.20261218-mount-x86.zip
```
