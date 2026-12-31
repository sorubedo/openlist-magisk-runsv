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
23ea6e5f8f52367eef959382484bbae0affdeb7f11c57aa8950c047a21d80c2d  openlist-runsv-4.2.11-beta.20261224-nomount-arm64-v8a.zip
66aeee30123bb50b9f202bd275e18118fdeb98eebeab6cc028460f7228ca3245  openlist-runsv-4.2.11-beta.20261224-nomount-armeabi-v7a.zip
8ae6912802fb8521b5094a51655008c0afb37ac1773904e79896768cb6070d02  openlist-runsv-4.2.11-beta.20261224-nomount-x86_64.zip
ed6521c191c326dd2cc0c4859ca071851e962f72043bcf4ca2f1e5e3d779ce9e  openlist-runsv-4.2.11-beta.20261224-nomount-x86.zip
b06ae7d7e20ed7a6f74e9f45469bebfdfbdd322f8c66531ce41832706cea3e73  openlist-runsv-4.2.11-beta.20261224-mount-arm64-v8a.zip
faf4dcc2a54a6fcf27daa5970b5c3fb185e85635d45085c0ac9164027d617dc7  openlist-runsv-4.2.11-beta.20261224-mount-armeabi-v7a.zip
2d8ce20bd2c49eef6b143e6b5d35cb9cfc02bbbebdd3e3f9f3fb70cb08c0c271  openlist-runsv-4.2.11-beta.20261224-mount-x86_64.zip
adefec0f17f9904f60f0c38717d65a1236a8f3ea594e14cd26924e1fb4f7f6fb  openlist-runsv-4.2.11-beta.20261224-mount-x86.zip
```
