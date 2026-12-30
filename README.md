# Linux 5.15 Kernel Port for Xiaomi Poco F3 (alioth)

An experimental forward-port of the Qualcomm CLO / Android13 msm-5.15 kernel to the Xiaomi Poco F3 (alioth / aliothin, Snapdragon 870 / SM8250 / kona), replacing the stock msm-4.19 kernel.

> WARNING — EXPERIMENTAL WORK IN PROGRESS
> This project is in active early bring-up. Flash strictly at your own risk. Always back up your working boot and dtbo partitions in custom recovery (OrangeFox / TWRP) before testing any build.

---

## Project Goals
* Boot Android 14+ (tested on AOSPA A14) natively on Linux 5.15 without uname spoofing.
* Enable a modern kgsl (graphics-kernel) ABI on SM8250 so newer Adreno GPU drivers (> v512.819) can run without bootloops.
* Compile all critical early-boot, display, and GPU drivers built-in (=y) to support Poco F3's legacy A/B partition layout (which lacks vendor_boot and vendor_dlkm partitions).

---

## Bring-Up Status

| Subsystem | Status | Notes |
|---|---|---|
| Kernel Compilation (Image, dtb, dtbo) | Working | Builds cleanly via GitHub Actions (Neutron Clang + LLVM) |
| Core SoC (kona Clock, RPMh, SMMU, UFS, USB) | Integrated | Configured built-in (=y) in alioth_defconfig |
| GPU (kgsl / graphics-kernel 5.15) | Integrated | CLO LA.VENDOR.13.2.1.c25 built-in; awaiting on-device runtime test |
| Display (MSM SDE + k11a OLED Panel) | Integrated | CLO LA.VENDOR.13.2.1.c25 built-in; awaiting on-device boot test |
| Touchscreen (focaltech_fts & xiaomi_touch) | Pending | Planned right after initial UI boot verification |
| Charging & Fuel Gauge (qpnp-smb5 / FG) | Partial | qpnp-smb5 enabled; fg-gen4 adaptation pending |
| Wi-Fi / Bluetooth (qcacld-3.0) | Pending | Deferred until minimal UI boot is stable |
| Audio (cs35l41), Haptics (aw8697), FP, NFC | Pending | Deferred post-minimal boot |
| Camera (camx) & Hardware Video Codecs (vidc) | Not Ported | Dependent on legacy 4.19 vendor HAL interfaces |

---

## Key Architecture & Porting Notes
* No vendor_boot Partition: Unlike native 5.15 GKI devices, alioth loads the kernel directly from the boot partition before /vendor is mounted. Therefore, essential drivers (kgsl, display-drivers, UFS, SPMI/PMIC, GENI buses, and pinctrl) are built directly into Image (=y).
* Device Tree (DTS / DTBO): Adapted from sm8250 4.19 board definitions (kona-v2.1.dtb + alioth-sm8250-overlay.dtbo) to match Linux 5.15 SM8250 clock (qcom,*-sm8250.h) and ADC5 (ADC5_*) bindings.
* Debugging (pstore / ramoops): Enabled by default (CONFIG_PSTORE_RAM=y, CONFIG_PSTORE_CONSOLE=y) so early boot panics can be inspected from recovery at /sys/fs/pstore/console-ramoops-0.

---

## Building Manually
export ARCH=arm64
export LLVM=1
export LLVM_IAS=1

make -j$(nproc) \
  KCFLAGS="-Wno-error -Wno-default-const-init-var-unsafe -Wno-unused-but-set-variable" \
  alioth_defconfig

make -j$(nproc) \
  KCFLAGS="-Wno-error -Wno-default-const-init-var-unsafe -Wno-unused-but-set-variable" \
  Image dtbs

Generated artifacts:
* Kernel image: arch/arm64/boot/Image
* Base DTB: arch/arm64/boot/dts/vendor/qcom/kona-v2.1.dtb
* Board DTBO: arch/arm64/boot/dts/vendor/qcom/alioth-sm8250-overlay.dtbo

---

## Credits & References
* Qualcomm / CodeLinaro (CLO): android13-5.15-keystone-qcom-release, graphics-kernel, and display-drivers (LA.VENDOR.13.2.1.c25)
* rofikkerneldev: Initial kona_msm-5.15 base tree
* re-noroi & FakeDreamer (kernel_sm8250): alioth 4.19 hardware DTS reference and AnyKernel3 setup
* evobmwevobmwl (kernel_xiaomi_joyeuse_5.10): Inspiration for bringing modern CLO kernels to legacy 4.14/4.19 Xiaomi devices
* osm0sis: AnyKernel3

---

## License
This kernel source code is licensed under GNU General Public License v2.0 (GPL-2.0). See COPYING for details.
