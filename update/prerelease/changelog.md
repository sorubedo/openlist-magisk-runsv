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
7986e9faea23d7eb551294201b35a3f5f2ce644affbc67b566587e3c8d5c51fd  openlist-runsv-4.2.11-beta.20261128-nomount-arm64-v8a.zip
58eeb8d7d150a1cfcbe53ecb2b86291a15d7d1a1f2feb7398d2cdc721cc53657  openlist-runsv-4.2.11-beta.20261128-nomount-armeabi-v7a.zip
5ae9ee896bccf5136e7073830d162f929a254951d4b41001c77b62b847798b9e  openlist-runsv-4.2.11-beta.20261128-nomount-x86_64.zip
758011e7d1cf6198ee44e7fa286c9e59f226b93d8f7501713977225055eef86f  openlist-runsv-4.2.11-beta.20261128-nomount-x86.zip
8a65eb578f7a89595e2569f03fa9f4a11daebae70ab186976bdc3baedd9b9e41  openlist-runsv-4.2.11-beta.20261128-mount-arm64-v8a.zip
27100671c1bc019bd53ccc552664eff0757c66c4a3deb275937b327a8faeab0d  openlist-runsv-4.2.11-beta.20261128-mount-armeabi-v7a.zip
2f2f38efde6672c1d67e3c7b2157abc8195591fddd788d5281989a9cb2060af9  openlist-runsv-4.2.11-beta.20261128-mount-x86_64.zip
5a4878fcc44405e8ec9142e6ca5c62d724bfdbb5532a5af87c8fc1af155f83b1  openlist-runsv-4.2.11-beta.20261128-mount-x86.zip
```
