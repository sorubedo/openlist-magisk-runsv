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
46be98d5575eeaa18c9d043adf41053873b65e4929b798c857376ebf456d900c  openlist-runsv-4.2.11-beta.20261208-nomount-arm64-v8a.zip
b328cce8e08c0258eef54d0bae2e6c68141b139aef4bb0e39f294bb88a515a19  openlist-runsv-4.2.11-beta.20261208-nomount-armeabi-v7a.zip
f8db9c8dfe0e2ce97c8ec86a4e3eda93c1a96e04df6925b9fb0b8b5dea496abc  openlist-runsv-4.2.11-beta.20261208-nomount-x86_64.zip
17e01fa60092fd5788763f7df60164596649ae094086eef9de52e9fd49335c08  openlist-runsv-4.2.11-beta.20261208-nomount-x86.zip
142faffa068308f68bc2a34fe4c4e90f531572712084a35d996f9a10ec68da81  openlist-runsv-4.2.11-beta.20261208-mount-arm64-v8a.zip
8ef6f1cd421a8f4456f1a66107ca7f65d3516ff4d6c413e8221ca9d605bcb31c  openlist-runsv-4.2.11-beta.20261208-mount-armeabi-v7a.zip
8b8a34d6523a16cd64f4c4c8b3173dc268c20b23d81141b00da166c4b49b2d1f  openlist-runsv-4.2.11-beta.20261208-mount-x86_64.zip
3ed0d8319e87df0f2c07ca1d30478eac22db371adc8fcc2967c57cd4ec1243f9  openlist-runsv-4.2.11-beta.20261208-mount-x86.zip
```
