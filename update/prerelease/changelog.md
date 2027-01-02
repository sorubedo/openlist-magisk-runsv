## Build information

| Component | Value |
| --- | --- |
| Module | openlist-runsv |
| Channel | prerelease |
| Module version | 4.2.11-beta.20261231 |
| OpenList upstream | [beta](https://github.com/OpenListTeam/OpenList/releases/tag/beta) |
| Upstream build time | 2026-12-31T09:23:08Z |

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
92f9e9df803f97b89b258bc11f4db75dacb2c259d99d18b41db147177aa0fa8b  openlist-runsv-4.2.11-beta.20261231-nomount-arm64-v8a.zip
31a875553c7b49f13fd6957afa52bd0a3e4abf4d5aba0cffa806140c77faa1d7  openlist-runsv-4.2.11-beta.20261231-nomount-armeabi-v7a.zip
52946239b2a38b135171ea6321659b7f0556072eae9bebd7513811d1cbee9aa2  openlist-runsv-4.2.11-beta.20261231-nomount-x86_64.zip
2eb9c5908639956b5bb45997890dca91d9b4488cd4ac8541afa0afbccb4cc1ed  openlist-runsv-4.2.11-beta.20261231-nomount-x86.zip
531a9964ef733c6989f5f4691aba499a8a1b94bc402f4193d6cac48ede0dc27c  openlist-runsv-4.2.11-beta.20261231-mount-arm64-v8a.zip
3d1f1744ec88146b77f7fa0b6c66026b9e1ffa75c6ec572d072bec385bd24716  openlist-runsv-4.2.11-beta.20261231-mount-armeabi-v7a.zip
f3975d52b3f10edb63cd27a80f78a4049c980eacea309faac7691994725bce2c  openlist-runsv-4.2.11-beta.20261231-mount-x86_64.zip
71b816e7d9892117db5fb48f8d6fb961d333d3f0f2544726bc3db077b4b8c0f6  openlist-runsv-4.2.11-beta.20261231-mount-x86.zip
```
