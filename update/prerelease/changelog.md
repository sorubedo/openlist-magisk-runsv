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
e0ade63a00eddc96cf6f06b6ea5ae8ae336dd00dbe183b5cd5a547678336d326  openlist-runsv-4.2.11-beta.20261224-nomount-arm64-v8a.zip
337155b84b7862bed4d443cd3d879e1b2690561b00f496044146bb2085df71ad  openlist-runsv-4.2.11-beta.20261224-nomount-armeabi-v7a.zip
da845fbdb294bac42ae23a039683545b6677206739e0838a61a0cfa4caf04394  openlist-runsv-4.2.11-beta.20261224-nomount-x86_64.zip
79ef19e01b638e06132258efecb129b5944809e648e999dea533825580a0cbe5  openlist-runsv-4.2.11-beta.20261224-nomount-x86.zip
8c102c8183bc42e6a68bfc656d164acff510a0090596a803bee0b9a910528db9  openlist-runsv-4.2.11-beta.20261224-mount-arm64-v8a.zip
fde81e6b4056046c8b48299e4c4e8e662f2237220988a888c0b16dacd822be16  openlist-runsv-4.2.11-beta.20261224-mount-armeabi-v7a.zip
b4d502b084a1dfb1ef4e4e4521eff287f99338bf5deecce9ccff60c0d04450ff  openlist-runsv-4.2.11-beta.20261224-mount-x86_64.zip
6c538834d3ded1dc7b209c892e62622e64db90d5e164cb578495a9c43d06c6e7  openlist-runsv-4.2.11-beta.20261224-mount-x86.zip
```
