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
ac75026639f596ec6116d04039b9c1bc2cdc83d82da323fef304c3cfef2288c1  openlist-runsv-4.2.11-beta.20261128-nomount-arm64-v8a.zip
efa9f1c6cea4d3e590376db8fb937fb0f8a71dfbd3dfff43ada91be406eb61a1  openlist-runsv-4.2.11-beta.20261128-nomount-armeabi-v7a.zip
d9669c8284e636d5a5af4385bd6533f5e0e844dd900a471e5da1919321fcc5fd  openlist-runsv-4.2.11-beta.20261128-nomount-x86_64.zip
366f8dd4ccbd408b830e9f73acd5bb28d9f3169ceee7b7f6f0cb919b9c043a12  openlist-runsv-4.2.11-beta.20261128-nomount-x86.zip
3c8505b5f5f6dd22f335760061303be21114d18ef4cce88bb5bfb86ba77b5300  openlist-runsv-4.2.11-beta.20261128-mount-arm64-v8a.zip
29ae62e11f120134a17864098fb97b421d4b28e5c721899cc24dd82ffb55be55  openlist-runsv-4.2.11-beta.20261128-mount-armeabi-v7a.zip
5eda110bc1d6d9b34e328c0c7ae7c62826ebe0e2fb40011442c14f69664b405a  openlist-runsv-4.2.11-beta.20261128-mount-x86_64.zip
965891334d3514f83f4324ec3230bad943d6df9013b5e582ce55b1d25cf3f04f  openlist-runsv-4.2.11-beta.20261128-mount-x86.zip
```
