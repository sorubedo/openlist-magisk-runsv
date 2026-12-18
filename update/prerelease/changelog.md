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
fd2b3deaf88fec401675ee642535e871d49a2bd449404cf95e1c7a858181b1cd  openlist-runsv-4.2.11-beta.20261208-nomount-arm64-v8a.zip
e65845916e71fee4af221290ec2232df379a423c250c8aeda9b6b229fa852f0c  openlist-runsv-4.2.11-beta.20261208-nomount-armeabi-v7a.zip
b2a2f1dabe845239da159cd37062a08f8d77b04a1128d695a496914566c85d47  openlist-runsv-4.2.11-beta.20261208-nomount-x86_64.zip
bf6ad493d53e7080f2dcc5691aa38789da9c151a40bb3162fce9576708641068  openlist-runsv-4.2.11-beta.20261208-nomount-x86.zip
3915ea47321b05e8996e15dab69fc274ad26f8d0002e83a48701753f2f95cba5  openlist-runsv-4.2.11-beta.20261208-mount-arm64-v8a.zip
89e5799ce40131ac5857db222b12e793c3474bd6596678f32131c24db9d9e790  openlist-runsv-4.2.11-beta.20261208-mount-armeabi-v7a.zip
d94a2a113dbf1e4758e0ffa0a866f19d14b80e84f8201cda8323a1fd671b63f4  openlist-runsv-4.2.11-beta.20261208-mount-x86_64.zip
8cb78669ac9d329efbeb8e4179d7c816d82dc6b688209bbf1d8188ea19c92f6e  openlist-runsv-4.2.11-beta.20261208-mount-x86.zip
```
