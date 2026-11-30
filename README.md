# Local manifest — Redmi Note 14 Pro+ 5G Global (`amethyst`, LineageOS 24.0)

`amethyst.xml` adds the device, kernel, vendor, and Xiaomi hardware repositories
needed to build **LineageOS 24.0 (Android 17 `CP2A`)** for the Xiaomi Redmi Note
14 Pro+ 5G Global (`24115RA8EG`, `OS3.0.307.0.WOPMIXM` firmware base).

Qualcomm CAF repositories (`device/qcom/sepolicy_vndr/sm8650`,
`hardware/qcom-caf/sm8650`, `hardware/qcom-caf/common`,
`vendor/qcom/opensource/*`) are deliberately omitted because LineageOS already
includes them in `snippets/lineage.xml`.

## Usage

```bash
mkdir -p ~/android/lineage-24.0
cd ~/android/lineage-24.0
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
git clone -b lineage-24.0 https://github.com/Daxandere/local_manifests .repo/local_manifests
repo sync -c -j8 --no-clone-bundle --no-tags

# Apply quiet_therm TYPE_SKIN patch for Thermal HAL headroom/skin reporting
git -C hardware/qcom-caf/thermal apply ../../../device/xiaomi/amethyst/patches/hardware_qcom-caf_thermal_quiet_therm.patch

unset OUT_DIR OUT_DIR_COMMON_BASE
source build/envsetup.sh
lunch lineage_amethyst-cp2a-user
m bacon
```

> To build with MiuiCamera instead of Aperture, switch `device/xiaomi/amethyst`
> to revision `lineage-24.0-miuicamera` in `amethyst.xml`.

## Repositories synced

| Path | Repository | Branch |
|---|---|---|
| `device/xiaomi/amethyst` | `Daxandere/android_device_xiaomi_amethyst` | `lineage-24.0` |
| `device/xiaomi/amethyst-kernel` | `Daxandere/android_device_xiaomi_amethyst-kernel` | `lineage-24.0` |
| `vendor/xiaomi/amethyst` | `Daxandere/proprietary_vendor_xiaomi_amethyst` | `lineage-24.0` |
| `hardware/xiaomi` | `LineageOS/android_hardware_xiaomi` | `lineage-24.0` |

## LineageOS 23.2 (Android 16)

For LineageOS 23.2, use the `main` branch of this repository instead of
`lineage-24.0`.
