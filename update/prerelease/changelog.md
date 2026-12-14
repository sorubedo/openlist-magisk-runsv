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
f79702f47df64096610752225a8a391c85321c9e90e0dc58b2f8bd65799cbd89  openlist-runsv-4.2.11-beta.20261208-nomount-arm64-v8a.zip
6c4623df13dba0c6324fad91fdbd66ba097bade6dea47b7d79cc78f534218b49  openlist-runsv-4.2.11-beta.20261208-nomount-armeabi-v7a.zip
1e064db89b4f0810f6cca54ead80b1f0a791c631fa860e2a03b9d81766a34746  openlist-runsv-4.2.11-beta.20261208-nomount-x86_64.zip
b1c5c2f1a8b9f9b17f31c1aeff156a03d30870672556871869e506eb43fd23c7  openlist-runsv-4.2.11-beta.20261208-nomount-x86.zip
fea66b6efb892d0935e27cfaa763f6134891c95608d9d7ac09432cc05b3862e6  openlist-runsv-4.2.11-beta.20261208-mount-arm64-v8a.zip
e3ca0b5e167538ae861cba0f7b2261e90a21fc55854b2b8f68a12f698f3cf597  openlist-runsv-4.2.11-beta.20261208-mount-armeabi-v7a.zip
83e3abf2ff487eb09ff7139c5b30e20a1758cdf95ae2132b1ed717c8cfbfbb1c  openlist-runsv-4.2.11-beta.20261208-mount-x86_64.zip
4271b12c4fdcd5b5e7a74a056348587361048e7a6292fa6951883b6bd2155f23  openlist-runsv-4.2.11-beta.20261208-mount-x86.zip
```
