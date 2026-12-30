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
caf3a00313d036287954e6df4295aa58e3b407a755dfcc1b2cf54c235a56491f  openlist-runsv-4.2.11-beta.20261224-nomount-arm64-v8a.zip
cf492517843264f216ac35864ab4313a1bf252040975ffe7169f7ea5d2727f0c  openlist-runsv-4.2.11-beta.20261224-nomount-armeabi-v7a.zip
2e062229b9e7e9f693c25dfdd3a8ef7db9c377ce894f205baaacd0e0bc99b2a2  openlist-runsv-4.2.11-beta.20261224-nomount-x86_64.zip
4ac0baa6796267c35c1467e7c4c7fb970fa0406d0c38f4f4825f70d66eae6fdf  openlist-runsv-4.2.11-beta.20261224-nomount-x86.zip
04e5b0d48273476a418a06c8268bb7d8b9d4c19837e1c8f23fd7a224a9d9cd69  openlist-runsv-4.2.11-beta.20261224-mount-arm64-v8a.zip
3da575e46603d5e7edebee8823318d5f3ea48e1b5abefef740f1708fdbbb5c9f  openlist-runsv-4.2.11-beta.20261224-mount-armeabi-v7a.zip
e4c608912cbeaa465ca79cdbb674fd89ee051aca136ba4dc4247aab13159a6af  openlist-runsv-4.2.11-beta.20261224-mount-x86_64.zip
bf8aa4ea947574906e143368695fbfef4e8462cf606510cdd50890d647c01ef9  openlist-runsv-4.2.11-beta.20261224-mount-x86.zip
```
