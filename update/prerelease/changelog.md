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
b31b4d4cce1f9d5248b4fa068f6e71018b83f08120a5332b443ed5a22713b64c  openlist-runsv-4.2.11-beta.20261208-nomount-arm64-v8a.zip
338d5b933dec6592e661eed894fbb34e7717f182c8e7ecf25bac7d6cf72c2208  openlist-runsv-4.2.11-beta.20261208-nomount-armeabi-v7a.zip
4d85950a21a74a7232a0d73453eb0c0f981858750fd6ceff7f959b5939b64a58  openlist-runsv-4.2.11-beta.20261208-nomount-x86_64.zip
01a089fb8de2d469aa6a942e35c08821cdcb5e3109f755589178fb4bd5f4940a  openlist-runsv-4.2.11-beta.20261208-nomount-x86.zip
ee9e9189221529dff669f0d032aa090cd900078b33b6ac240f3a84c1041288a9  openlist-runsv-4.2.11-beta.20261208-mount-arm64-v8a.zip
da0cf659d7f60a70529878b39bba220293d34d13228041f8d7a90966ac1ac7de  openlist-runsv-4.2.11-beta.20261208-mount-armeabi-v7a.zip
369b7fe53fe648e671fc055a7641bc6d7218a9301ab71ab6b73a675b2e82e258  openlist-runsv-4.2.11-beta.20261208-mount-x86_64.zip
2580b73f30c9b44331826b303db9a89ae509958101cf8a2030cc69c07cb2f917  openlist-runsv-4.2.11-beta.20261208-mount-x86.zip
```
