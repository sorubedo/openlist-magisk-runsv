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
17fc54ac8ccc810e7e411267c3577ed8371f8438ee02dcac4c0abc853d9680e9  openlist-runsv-4.2.11-beta.20261128-nomount-arm64-v8a.zip
0c11f34ea83606f3fdafcf60a633ae6b372d2ec9f51036e75681673136a8d74a  openlist-runsv-4.2.11-beta.20261128-nomount-armeabi-v7a.zip
0ae18f7150aa4fe3ec2cd03ebfffabc69745e457b9009c07b18370071d5577a1  openlist-runsv-4.2.11-beta.20261128-nomount-x86_64.zip
b92630e45770a28d2015805237ffff07b6eb69202462896173f3818d2b94043f  openlist-runsv-4.2.11-beta.20261128-nomount-x86.zip
0d7921be04626d2ead11f01c2b5058be8d10816150b3491d4176630d289c26ab  openlist-runsv-4.2.11-beta.20261128-mount-arm64-v8a.zip
bc14372ea24ee9aba7cf0f906afd9f34aefb4b6d036e261d7f4a7057bc27b8d0  openlist-runsv-4.2.11-beta.20261128-mount-armeabi-v7a.zip
c1bae8cb7100e22028375f7ad05adf92e3a8636406faf245399dac09ef3f75bd  openlist-runsv-4.2.11-beta.20261128-mount-x86_64.zip
b607f04337e666a29ecf92517aa4c7043f994dd429e91123fce8074227123251  openlist-runsv-4.2.11-beta.20261128-mount-x86.zip
```
