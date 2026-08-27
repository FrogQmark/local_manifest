# Local Manifests for Motorola SM7450 (Motorola Edge 50 / tank)

This repository contains the local manifest for building LineageOS 23.2 / AOSP based ROMs for Motorola SM7450 devices (`tank` / `sm7450-common`).

## Included Repositories

* **Device Trees:**
  * [`android_device_motorola_tank`](https://github.com/ajimsjames/android_device_motorola_tank) -> `device/motorola/tank`
  * [`android_device_motorola_sm7450-common`](https://github.com/ajimsjames/android_device_motorola_sm7450-common) -> `device/motorola/sm7450-common`
* **Vendor Trees:**
  * [`proprietary_vendor_motorola_tank`](https://github.com/ajimsjames/proprietary_vendor_motorola_tank) -> `vendor/motorola/tank`
  * [`proprietary_vendor_motorola_sm7450-common`](https://github.com/ajimsjames/proprietary_vendor_motorola_sm7450-common) -> `vendor/motorola/sm7450-common`
* **Kernel Trees:**
  * [`android_kernel_motorola_sm7450`](https://github.com/ajimsjames/android_kernel_motorola_sm7450) -> `kernel/motorola/sm7450`
  * [`android_kernel_motorola_sm7450-modules`](https://github.com/ajimsjames/android_kernel_motorola_sm7450-modules) -> `kernel/motorola/sm7450-modules`
  * [`android_kernel_motorola_sm7450-devicetrees`](https://github.com/ajimsjames/android_kernel_motorola_sm7450-devicetrees) -> `kernel/motorola/sm7450-devicetrees`
* **Hardware:**
  * [`LineageOS/android_hardware_motorola`](https://github.com/LineageOS/android_hardware_motorola) -> `hardware/motorola`

## Usage

In your ROM root directory:
```bash
git clone https://github.com/ajimsjames/local_manifest.git -b lineage-23.2 .repo/local_manifests
```
Then run:
```bash
repo sync
```
