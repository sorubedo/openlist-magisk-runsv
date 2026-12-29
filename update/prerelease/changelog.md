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
a5d5fe57853517ff53df56be29d9b51e7193785faefc0f9cea5018d825729534  openlist-runsv-4.2.11-beta.20261224-nomount-arm64-v8a.zip
2cfdb15f03211929a1e087b9e88b41bf1ef64f87503481b62065baeb82e57f9b  openlist-runsv-4.2.11-beta.20261224-nomount-armeabi-v7a.zip
ac62dad7e602a706a5aa40be286de69f4b59fde2f313c33a9785c61deb32c358  openlist-runsv-4.2.11-beta.20261224-nomount-x86_64.zip
aac9bf194ed29255e68b74c750c7f479a5c29765eb15a4fc30f5bba606f5dc7e  openlist-runsv-4.2.11-beta.20261224-nomount-x86.zip
ccf4558523ea13b94b62c191251392e25f0df1a2d704e81d99be33fdb1ee269c  openlist-runsv-4.2.11-beta.20261224-mount-arm64-v8a.zip
76e663496577e3fef33dde5fdb6a1da35f5a7a258eaab0009e8416746b281eef  openlist-runsv-4.2.11-beta.20261224-mount-armeabi-v7a.zip
dde7ae59fed8f10d163f77e4171825e17d2d2a87ac8e1dd8b4c1f4ce6f7138e4  openlist-runsv-4.2.11-beta.20261224-mount-x86_64.zip
0205fd2cf406b29061a8ffb1a03ff5500a12c3c7119f523a7e1cd25669e08836  openlist-runsv-4.2.11-beta.20261224-mount-x86.zip
```
