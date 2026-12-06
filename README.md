# LineageOS 24.0 Device Tree for Xiaomi POCO F5 / Redmi Note 12 Turbo (`marble`)

Fork of [fiqri19102002/android_device_xiaomi_marble](https://github.com/fiqri19102002/android_device_xiaomi_marble) configured for LineageOS 24.0 with Linux 6.6 (Kleaf), KernelSU-Next, and SUSFS.

## Build Specifications

| Parameter | Value |
| :--- | :--- |
| Device Codename | `marble` / `marblein` |
| SoC | Qualcomm Snapdragon 7+ Gen 2 (SM7475 / `sm8450-6.6`) |
| ROM | LineageOS 24.0 (`UNOFFICIAL`) |
| Android Version | 17 (API 37) |
| Security Patch | `2026-11-01` |
| Build Date | `2026-12-01` (`19:31:06 CET`) |
| Kernel | Linux 6.6 (Kleaf) + KernelSU-Next + SUSFS |
| Kernel Source | [theonix-dev/android_kernel_xiaomi_marble-6.6](https://github.com/theonix-dev/android_kernel_xiaomi_marble-6.6/tree/lineage-24.0-6.6-ksun-susfs) |

## Hardware Specifications

| Component | Specification |
| :--- | :--- |
| Platform | Snapdragon 7+ Gen 2 (SM7475) |
| RAM & Storage | 8GB/256GB, 12GB/256GB, 12GB/512GB, 16GB/1024GB (LPDDR5, UFS 3.1) |
| Display | 6.67" AMOLED, 120Hz, 2400x1080 (395 ppi) |
| Rear Camera | 64MP wide, 8MP ultra-wide, 2MP macro |
| Front Camera | 16MP |
| Battery | 5000 mAh |

## Build Instructions

```bash
mkdir -p lineage-24.0 && cd lineage-24.0
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
mkdir -p .repo/local_manifests
curl -sL https://raw.githubusercontent.com/theonix-dev/android_device_xiaomi_marble/lineage-24.0-6.6/local_manifests/marble-6.6.xml -o .repo/local_manifests/marble-6.6.xml
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags

# Apply build/soong patch
git -C build/soong apply ../../device/xiaomi/marble/patches/build_soong.patch

# Build
source build/envsetup.sh
breakfast marble
m bacon
```

## Flashing Instructions

Pre-built images (`lineage-24.0-20261201-UNOFFICIAL-marble.zip`, `boot.img`, `dtbo.img`, `vendor_boot.img`, `recovery.img`, `vbmeta.img`, `vbmeta_system.img`, `vendor_dlkm.img`, `dtb.img`, `kernel`) are available under [Releases](https://github.com/theonix-dev/android_device_xiaomi_marble/releases).

### 1. Fastboot (Initial / Clean Install)

```bash
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash recovery recovery.img
fastboot flash vbmeta vbmeta.img
fastboot flash vbmeta_system vbmeta_system.img
fastboot reboot recovery
```

### 2. Recovery Sideload

In LineageOS Recovery:
1. Select **Factory reset** -> **Format data/factory reset** (required for clean install).
2. Select **Apply update** -> **Apply from ADB**.
3. Run:

```bash
adb sideload lineage-24.0-20261201-UNOFFICIAL-marble.zip
```

4. Reboot to system.

## Release Checksums (SHA-256)

```text
e831e21e54295ae88b70e27a84eed9dabe17133ae57f5553161484ea9e6c2ad3  lineage-24.0-20261201-UNOFFICIAL-marble.zip
5de0ea825ca461ef7db04a614c782fd3202ab860fec38ff80db7ff20c588debb  boot.img
ec7da9fc224c5aeb93f67bbafeaa3d87d03200ee4b4cb036c9f1f6ac81d4553a  dtbo.img
4bb8fb37221722b4923ffc790b7f646fa7ebbaafb663231d6721853310b1ae19  vendor_boot.img
6dda2907815b8105199cd2a61efa3187efc2d347301bc5452634efa2e46e3bfe  recovery.img
bedfbbb26f9a2482c9ba9fe0f584ef783c102b929b45395998562b259ebb60fb  vbmeta.img
3d0d148ab0f5c6f2252960ccc59fb77bec1662e43daf1142ab5dfe6193751049  vbmeta_system.img
fdb731df7541aa5ca8a48770ce06a3757b3d8f8b4668b5fb75c57e8832db4f1d  vendor_dlkm.img
73ea6c91b2664ca9ac513ca8aac1b348b66a85877f5a92503101951ba0c0272a  dtb.img
0b9aa13dfd2368fe96a64aba861478054cb178b456dd1e3304aa576e290f242d  kernel
```

## Credits & Upstream Contacts

- **Fiqri Ardyansyah** (`@fiqri19102002`) — Author of the upstream device tree, Linux 6.6 Kleaf kernel trees, and SM8450 CAF HAL forks:
  - GitHub: [https://github.com/fiqri19102002](https://github.com/fiqri19102002)
  - Web: [https://fiqri19102002.github.io](https://fiqri19102002.github.io)
  - Upstream Device Tree: [fiqri19102002/android_device_xiaomi_marble](https://github.com/fiqri19102002/android_device_xiaomi_marble)
  - Upstream Kernel: [fiqri19102002/android_kernel_xiaomi_marble](https://github.com/fiqri19102002/android_kernel_xiaomi_marble)
- **pavelc4-labs** (`@pavelc4-labs`) — Maintainer of `marble` vendor blobs (`lineage-24.0-6.6`):
  - GitHub: [https://github.com/pavelc4-labs](https://github.com/pavelc4-labs)
  - Vendor Tree: [pavelc4-labs/vendor_xiaomi_marble](https://github.com/pavelc4-labs/vendor_xiaomi_marble)
- **The LineageOS Project** — Base OS platform (`lineage-24.0`):
  - GitHub: [https://github.com/LineageOS](https://github.com/LineageOS)
