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
98b6cc8b5b282cbf479da7c6991b09443c9a3aad7407a341d6124f64cd843608  openlist-runsv-4.2.11-beta.20261224-nomount-arm64-v8a.zip
f6f5b6d43690cea80829b33d504ad0482ec3883438a86ee46030e316c5710549  openlist-runsv-4.2.11-beta.20261224-nomount-armeabi-v7a.zip
a5153e598004510976646b1d9221225513a24ae68c442bb6edb0fe498924800e  openlist-runsv-4.2.11-beta.20261224-nomount-x86_64.zip
7e00d5c64a77456967dfdac4256081e0d18131064434244fc5ef1c08b0aa2a92  openlist-runsv-4.2.11-beta.20261224-nomount-x86.zip
9ba0922815b3cf123a894a9c628dc2889dc5befb0256fc769dd253bbaa4e8439  openlist-runsv-4.2.11-beta.20261224-mount-arm64-v8a.zip
a6fc63087744e03cb89822e4983a49967cb2d7efac16ea559ca9479c74ddce62  openlist-runsv-4.2.11-beta.20261224-mount-armeabi-v7a.zip
068de66db7e16ac1f1aea3bebb06337828eacdfdc0b91b381a4704b4a53a86c7  openlist-runsv-4.2.11-beta.20261224-mount-x86_64.zip
4deafee901a8d361db0e309772eb7d830cc9310cc1b40662ab8ecf4e0e5afdfe  openlist-runsv-4.2.11-beta.20261224-mount-x86.zip
```
