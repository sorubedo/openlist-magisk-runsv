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
e82fd83c673f9e5a1ffb101b4edcd4a19ba1c6e6f552e1088068272ff2c4f84a  openlist-runsv-4.2.11-beta.20261208-nomount-arm64-v8a.zip
3a2f1d39923f4e979755860330cf1e8876c82e316bc3011e63c521abe8cfaa40  openlist-runsv-4.2.11-beta.20261208-nomount-armeabi-v7a.zip
5d89cbed1944e758bbd17ca3dda7b6ddb212213719cb9f40048c1a61325e760f  openlist-runsv-4.2.11-beta.20261208-nomount-x86_64.zip
d2fa419673256d9a4ea2a9e897ed2747a3183a8cd981498bb5bdcb0943a95ea1  openlist-runsv-4.2.11-beta.20261208-nomount-x86.zip
fb9d8666c45a5007e74202585dff2aa4a28d2c79bafd7330224203c4a400d0c4  openlist-runsv-4.2.11-beta.20261208-mount-arm64-v8a.zip
8120fff4ffeb86abf40e7223feafd84af795909b3fed4432433f3a25ba5b7834  openlist-runsv-4.2.11-beta.20261208-mount-armeabi-v7a.zip
9cdc90820ea577e2095e630f20fec074ec95363f50bc02021c7aafbf24ee60ed  openlist-runsv-4.2.11-beta.20261208-mount-x86_64.zip
8b97a842d57a6b04f95da3593752d405f29f58224710b45e8c4d0213264ad230  openlist-runsv-4.2.11-beta.20261208-mount-x86.zip
```
