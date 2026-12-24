## Build information

| Component | Value |
| --- | --- |
| Module | openlist-runsv |
| Channel | prerelease |
| Module version | 4.2.11-beta.20261220 |
| OpenList upstream | [beta](https://github.com/OpenListTeam/OpenList/releases/tag/beta) |
| Upstream build time | 2026-12-20T16:05:47Z |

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
2350373649da4b7cdceaaa59f9a7099bd4a4d8257d294d3ac3e0fb75a3206372  openlist-runsv-4.2.11-beta.20261220-nomount-arm64-v8a.zip
8bf1a435c9ece69388d0e6c3bc9e5e1daa99060e07e8d681fe90b05bb9e53da9  openlist-runsv-4.2.11-beta.20261220-nomount-armeabi-v7a.zip
b443b14eef915c9671ec508e756b15686dbe4de4045e4fa12d6db8a32ad9a29f  openlist-runsv-4.2.11-beta.20261220-nomount-x86_64.zip
7a1776e43c185db16312ff9a92b05ca06253d2f7d7df18d51b62c4f35c72cbdc  openlist-runsv-4.2.11-beta.20261220-nomount-x86.zip
fe5dc387357f303912c81c99e547c598f9157dd9987a11df2f1c5102651aa810  openlist-runsv-4.2.11-beta.20261220-mount-arm64-v8a.zip
2e6d9fc16c555c28bc25a826aebf2659ba6e2b99a3b0689cbf6db058c1eb2268  openlist-runsv-4.2.11-beta.20261220-mount-armeabi-v7a.zip
0400d8f5f57731dfc2e04ed6bfd6f88ebebf5ff8ce3548b2c342b30a5a101d44  openlist-runsv-4.2.11-beta.20261220-mount-x86_64.zip
cc206abb49774c04ee2590a6ac7570ab90390712baa05ece928b93b41605fb91  openlist-runsv-4.2.11-beta.20261220-mount-x86.zip
```
