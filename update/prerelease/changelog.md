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
63dc8c1e76a37bb640f5c5f54128c591738f58198a26abe9598be6811ef74757  openlist-runsv-4.2.11-beta.20261231-nomount-arm64-v8a.zip
3803d38ad6a85e88daf1a70651e42d536459c5cc6196c26c1df92fc7505ce303  openlist-runsv-4.2.11-beta.20261231-nomount-armeabi-v7a.zip
a97fe00e386896ec158cdaee42fc2e17c8210aa9eba41ffcb8affae4b33fa1f7  openlist-runsv-4.2.11-beta.20261231-nomount-x86_64.zip
9963204fa3e8b7b8238c38074b28c5cc86f036336435daaa80fc73cfd060e77f  openlist-runsv-4.2.11-beta.20261231-nomount-x86.zip
65c3e92b406b4669453559e7b4a4ab8e5650ed209f7868c744bd64a959dbd759  openlist-runsv-4.2.11-beta.20261231-mount-arm64-v8a.zip
8bddf737156afa96692fbfcf2c4893f62d2a2bdf6195f2c6a0185cd877e5dc5a  openlist-runsv-4.2.11-beta.20261231-mount-armeabi-v7a.zip
06460d7953fd2f7d824861d6fa9eed617c9fc7906c0479de0f6ece04938b2908  openlist-runsv-4.2.11-beta.20261231-mount-x86_64.zip
cf6eb9ba8efc72eb7a8d9a3a2813e8b0dde4eaa8ca6de8248db330d665964ff3  openlist-runsv-4.2.11-beta.20261231-mount-x86.zip
```
