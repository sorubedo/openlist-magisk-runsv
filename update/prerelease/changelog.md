## Build information

| Component | Value |
| --- | --- |
| Module | openlist-runsv |
| Channel | prerelease |
| Module version | 4.2.11-beta.20261218 |
| OpenList upstream | [beta](https://github.com/OpenListTeam/OpenList/releases/tag/beta) |
| Upstream build time | 2026-12-18T15:33:49Z |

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
172681999b6d50bab8cad40f82cadf92def54553c5b704201a425dd7fb3a3149  openlist-runsv-4.2.11-beta.20261218-nomount-arm64-v8a.zip
1ce5faa254df1cb9791bc49db05f852130502c6012609ac4ec5685e55a9f96dd  openlist-runsv-4.2.11-beta.20261218-nomount-armeabi-v7a.zip
b183750e6b05d85e195737d662a44597ebb6b0707bbba67b08c2cfe26dcf1da2  openlist-runsv-4.2.11-beta.20261218-nomount-x86_64.zip
738497e3a83dc4477c265135ac443c43bfdd8162ab5039f0ce3915a171f80c7c  openlist-runsv-4.2.11-beta.20261218-nomount-x86.zip
3fbed90cf12b6efc2c52435cf67bf1d91da68dac85d9fdf8d717c2f144a12468  openlist-runsv-4.2.11-beta.20261218-mount-arm64-v8a.zip
24b7e4f09635ddbfd9ab6b9191f857a7706a1dc63210365c8bfe31f183c5958f  openlist-runsv-4.2.11-beta.20261218-mount-armeabi-v7a.zip
ab082eb09cba874ea1ab39dbe730dec72bfe7154a8aafe78b7a4e07d232df6ca  openlist-runsv-4.2.11-beta.20261218-mount-x86_64.zip
b03724f4e5ff2c0e949ea842c0b187b157694d60c68e4dcba7d41333ee273a82  openlist-runsv-4.2.11-beta.20261218-mount-x86.zip
```
