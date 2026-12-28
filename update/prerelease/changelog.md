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
2fbc1b7251636d8d8e0bae823fe126239f4f4b618b8c416f3f467f8004845f2c  openlist-runsv-4.2.11-beta.20261224-nomount-arm64-v8a.zip
e1e092d594ecbe124fafbb3ef865ab8a51a0ec3dbce37dd8580037cc44d3c342  openlist-runsv-4.2.11-beta.20261224-nomount-armeabi-v7a.zip
9f66f83053620b1660c26d4848d08780d20835e69990408f64f9ca929fa2464c  openlist-runsv-4.2.11-beta.20261224-nomount-x86_64.zip
6271aeaf7da2d2be0cbf479db076f017183ceb2628c2f4176b67e1c1de342743  openlist-runsv-4.2.11-beta.20261224-nomount-x86.zip
a81be98bf078e7179e65329125b6e346ce30f1971d46021d8b06fb62576f9544  openlist-runsv-4.2.11-beta.20261224-mount-arm64-v8a.zip
fb0d972d733d6b7705352e986b82a957fba1eeeb5affbe0e40b136773dd1c3f0  openlist-runsv-4.2.11-beta.20261224-mount-armeabi-v7a.zip
ff8935867a660212e6e27c549ce8cc96dd83690584d2cbd51b01dd29fb8f0aae  openlist-runsv-4.2.11-beta.20261224-mount-x86_64.zip
3f0792de4afb4f0b189af45ec59a872d07b18dd7d7cf09c0b3c93886bc8889b6  openlist-runsv-4.2.11-beta.20261224-mount-x86.zip
```
