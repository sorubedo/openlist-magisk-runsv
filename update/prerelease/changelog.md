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
bedff8bef5b7af244dffae418a5e56b19f15ba69fb590dc60bd117ef63a7bb3d  openlist-runsv-4.2.11-beta.20261220-nomount-arm64-v8a.zip
5d3de87c47dfd057c07c271bd7d77d897d9925d3d0e6a398cc25b8e30eea147f  openlist-runsv-4.2.11-beta.20261220-nomount-armeabi-v7a.zip
7ad08c014cd253f0d500d126622e97c067bbed4255b640423d8c847c141710ed  openlist-runsv-4.2.11-beta.20261220-nomount-x86_64.zip
7d594d46ad0136ac872b361b2e0e729935a2e4610a52400e5869481e55284ce3  openlist-runsv-4.2.11-beta.20261220-nomount-x86.zip
2528e67cc00387d5ffdaaca1a684b6895e5bd17c786e1cfafde87a8909d33e2e  openlist-runsv-4.2.11-beta.20261220-mount-arm64-v8a.zip
c4c033f1b0c88999f86262ee7a28e08433ea92f33aabb928d1b2b21ddf2aa6c9  openlist-runsv-4.2.11-beta.20261220-mount-armeabi-v7a.zip
ac2ed450467923f02ef7d08ee98cd010195db27e33e708c9dfecd47161d41e9e  openlist-runsv-4.2.11-beta.20261220-mount-x86_64.zip
85fe5f87560138a863acecffed0ed8955e52ada11195e3a4e98190cc70420737  openlist-runsv-4.2.11-beta.20261220-mount-x86.zip
```
