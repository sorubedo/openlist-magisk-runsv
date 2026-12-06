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
8265649542974bfe001748589f92393037050313afe1893372ab636d10b5aa98  openlist-runsv-4.2.11-beta.20261128-nomount-arm64-v8a.zip
4bfa415ff013d17c129e3ff8ca0d7e12d6a70ce74fe4c3e8768ad4d0949c0a09  openlist-runsv-4.2.11-beta.20261128-nomount-armeabi-v7a.zip
0707bd92a2737b36835b4411fc9eab2abde5419d708175bc8a38a243daaf2181  openlist-runsv-4.2.11-beta.20261128-nomount-x86_64.zip
d96fe08d85040d5844a672afa79a85fec7541367fbfc787cabcdf2627336c8a6  openlist-runsv-4.2.11-beta.20261128-nomount-x86.zip
bc4a0bf52306de3f0ab63854d9efc2f3f9f823350ed5474d59708c8e9257d21d  openlist-runsv-4.2.11-beta.20261128-mount-arm64-v8a.zip
5f5acc0fc25c609f0ae0c567bebaeab320378fe6ee299600afc95e3683cd2b81  openlist-runsv-4.2.11-beta.20261128-mount-armeabi-v7a.zip
3927203ab4c51f503cc62097a25c03ef225db0a44d4431beb1ba1ea2b4354da6  openlist-runsv-4.2.11-beta.20261128-mount-x86_64.zip
b39cdee3447d48c1c5daa23dce039ddeb9d60b419ffef5b1bfa17a0343afe005  openlist-runsv-4.2.11-beta.20261128-mount-x86.zip
```
