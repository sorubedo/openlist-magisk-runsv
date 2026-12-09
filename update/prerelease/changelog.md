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
e5e7e90d75d964f3463d697469720c7121e66e2825a7175c54a05dcb1e5fc8eb  openlist-runsv-4.2.11-beta.20261208-nomount-arm64-v8a.zip
4495e7d38eaf9c8b087c61da4ddc1416a319d73f4d58d988bffd82e40e2fb44b  openlist-runsv-4.2.11-beta.20261208-nomount-armeabi-v7a.zip
8ffa7ca974c75f83d73a02144780d998cb0226dc84a71bcac3762d4846748203  openlist-runsv-4.2.11-beta.20261208-nomount-x86_64.zip
1cbb343f869d8efc6fa10a9c232b30dbf3f606fb7cf41ba68d9ea910386c910f  openlist-runsv-4.2.11-beta.20261208-nomount-x86.zip
0dd60bc42861c32aec9cc47e6cca3f12135654de6cc49539bd50e94ec315509d  openlist-runsv-4.2.11-beta.20261208-mount-arm64-v8a.zip
1acf4e71eb943197f8947e8ef52d525a71911cb7295cc42919e382f34ab8cde6  openlist-runsv-4.2.11-beta.20261208-mount-armeabi-v7a.zip
43eabd20269fdfacb00b04dc13f529490b6fa3f30f62b9315581872854d5343e  openlist-runsv-4.2.11-beta.20261208-mount-x86_64.zip
ff551ff6c4ac0f190197258f36cbff54bff03d9b677a6349174504fe582b5901  openlist-runsv-4.2.11-beta.20261208-mount-x86.zip
```
