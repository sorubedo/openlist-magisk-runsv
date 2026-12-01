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
9355b884a64eced318497dc722673190d6b001e3f761fe16ebe7c1a27113ed7f  openlist-runsv-4.2.11-beta.20261128-nomount-arm64-v8a.zip
dc73a7e386159193ec178901b56faffa3895389742743ee180b5062050243a75  openlist-runsv-4.2.11-beta.20261128-nomount-armeabi-v7a.zip
a35a3e615aaf530090311fd52dce3965fe8eb6b0dc60e27b95a311b411616dcc  openlist-runsv-4.2.11-beta.20261128-nomount-x86_64.zip
28d42a35ab8fddb7b771cb2ae844260760ca8589d95aa5506863f58c73728079  openlist-runsv-4.2.11-beta.20261128-nomount-x86.zip
06ba3e2ddb567feac9bb5421f6dcbd4901d219717603c8690134f3a827159692  openlist-runsv-4.2.11-beta.20261128-mount-arm64-v8a.zip
fecbb7ed1a48f298ed5dff229b14c48547c4d8dcec1bd745084d3eb67cc16c1c  openlist-runsv-4.2.11-beta.20261128-mount-armeabi-v7a.zip
4632ac72dcda3e6b4ade933081d7fa47af4ffe9275d4e91c614c329830d3d02e  openlist-runsv-4.2.11-beta.20261128-mount-x86_64.zip
d7bac9458c527e9b6c17202e6dad72939f409be49cb841877ad7db855cf4c699  openlist-runsv-4.2.11-beta.20261128-mount-x86.zip
```
