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
0c0d018a80428d5870bc1bb188430a8840aa1a360a173cff68a48bb2d42e7d86  openlist-runsv-4.2.11-beta.20261208-nomount-arm64-v8a.zip
0da813c6ec577318cc0bb5d43c23c2f4740234f92c08e4a693ea254d2771614c  openlist-runsv-4.2.11-beta.20261208-nomount-armeabi-v7a.zip
99b28ebb7c66f14f5de2971b066139875874222d8efb430ceb5a65d0b2514d8f  openlist-runsv-4.2.11-beta.20261208-nomount-x86_64.zip
20230436b1f8cfd08f55b9507c3e58799c848cad3fdacb13f5209db901992b39  openlist-runsv-4.2.11-beta.20261208-nomount-x86.zip
e096e1b4e058849c50c458fbca4511fd64f95b0c84cbaa05b8877b60ea1081dd  openlist-runsv-4.2.11-beta.20261208-mount-arm64-v8a.zip
2081d138de80d1f88cd591e2762f67d65c3072341e2d13fae653a7ba211f0890  openlist-runsv-4.2.11-beta.20261208-mount-armeabi-v7a.zip
41672a1d0646ead67ae8aa965daefde4f6ffd1c23edf86fd081c703ad93b0672  openlist-runsv-4.2.11-beta.20261208-mount-x86_64.zip
2974ad99c65a8f11ef7e6a998632c9330b1da8e0c0dc0f961c0dd699f6fbc6cf  openlist-runsv-4.2.11-beta.20261208-mount-x86.zip
```
