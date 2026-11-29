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
8e43d6e46d0c47d91c9d4e69f9d8c446f7eda8eadb6dc5d24a8b5aa221b8c2bc  openlist-runsv-4.2.11-beta.20261128-nomount-arm64-v8a.zip
c8603165a58e73a0435c4713b33dbc86a47c9c827d00ac06c3bfe24c932770e1  openlist-runsv-4.2.11-beta.20261128-nomount-armeabi-v7a.zip
0fc369cb793b7e99468f4141b27e15f1839e6289d61c2bd13a52f37dbcbf762c  openlist-runsv-4.2.11-beta.20261128-nomount-x86_64.zip
11c1c8dd376dc9056a7e1dca32db965991e9dc2d0c6eea434644a7151d7372b7  openlist-runsv-4.2.11-beta.20261128-nomount-x86.zip
904d81ef6bea334deb525e8792a3f4895861e17fc62199459f4784cc2f9b3c89  openlist-runsv-4.2.11-beta.20261128-mount-arm64-v8a.zip
a4900b241cb9edfd3be3a99d39992fd7bd551d2e008495a9c4e714e82ef8ba80  openlist-runsv-4.2.11-beta.20261128-mount-armeabi-v7a.zip
052102b906fcd42998f5188a2d967beb166aabaa03460934635952966010ccf4  openlist-runsv-4.2.11-beta.20261128-mount-x86_64.zip
34e3365c0ff46dcccc4ae135e5ebe05d09a58e3a82753172fff7533784eab88f  openlist-runsv-4.2.11-beta.20261128-mount-x86.zip
```
