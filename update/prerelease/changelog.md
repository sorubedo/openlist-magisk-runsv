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
e2350a37bd10e64da46e0472026a0870ce7dfd482aab14eb1dfb2688b3cfdb8a  openlist-runsv-4.2.11-beta.20261220-nomount-arm64-v8a.zip
f7ca8aa783fc05155978248d781c911123df163401153ef8b5ca0017ed0ce36a  openlist-runsv-4.2.11-beta.20261220-nomount-armeabi-v7a.zip
aefe18002f05267de4efc42be38215adf59af7ae6c467df794dcc0806452bf5f  openlist-runsv-4.2.11-beta.20261220-nomount-x86_64.zip
194f72bad5953f76cfed10a38c582b69f6d839c8ffcc2160895aa314b119398c  openlist-runsv-4.2.11-beta.20261220-nomount-x86.zip
05e114e6ce9a4aa70424ca7452ac454454a0626a0dbda499d3375ad790f7fb15  openlist-runsv-4.2.11-beta.20261220-mount-arm64-v8a.zip
fb98c8d93b04ea2e68cb71fa2337be0708a7974a8ba87a299ecde6e71f420ae4  openlist-runsv-4.2.11-beta.20261220-mount-armeabi-v7a.zip
d73f4f3027ceb4c1644398ed18b109cb4354739f6e2e7a3e6408bced222a3914  openlist-runsv-4.2.11-beta.20261220-mount-x86_64.zip
efe4bd984ff6f88e374d2209714d6fc14accd3f95adcd90b0097bc2236b23956  openlist-runsv-4.2.11-beta.20261220-mount-x86.zip
```
