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
127d0cd598002abd8ef6e45a93d14b5a90199298680b18307cacb470c5457e2b  openlist-runsv-4.2.11-beta.20261208-nomount-arm64-v8a.zip
630f99d458fbed0a8313795ea307ff82f5218768cda71ba2a51b5b83d43e56dd  openlist-runsv-4.2.11-beta.20261208-nomount-armeabi-v7a.zip
9d7f08597465778d30ffce5d907d0398aa2db7a7542b3b7f99eaf7024c2e910e  openlist-runsv-4.2.11-beta.20261208-nomount-x86_64.zip
766041bc819d6ddf037302304901b2bdc7d7a614c22d568bff9da08c1033fc26  openlist-runsv-4.2.11-beta.20261208-nomount-x86.zip
048368df3f1c913a7ad5f3465987821381e0f690dc0459cd47b2c70c04780e20  openlist-runsv-4.2.11-beta.20261208-mount-arm64-v8a.zip
16d51590b4564efd9ea78877c5dec5e18a18943a8468dbb2b9fb0c4c4b66deea  openlist-runsv-4.2.11-beta.20261208-mount-armeabi-v7a.zip
f057a59b5321b356605689b1f9d6713d9a1f89dc5bfab0a110a8d0309996223f  openlist-runsv-4.2.11-beta.20261208-mount-x86_64.zip
0fd4f78563f96ab739b74c44344415cb28c3776d442db05b450347bd12ebdec2  openlist-runsv-4.2.11-beta.20261208-mount-x86.zip
```
