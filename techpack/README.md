# Qualcomm GPU and display sources

The KGSL and display-driver snapshots use CodeLinaro mirror branches
`LA.VENDOR.13.2.1.c25`:

- `CodeLinaro-mirror/la_platform_vendor_qcom_opensource_graphics-kernel`,
  commit `0f6b163c0a2c29fa9273cd6f43d6bf70c5449fd0`
- `CodeLinaro-mirror/la_platform_vendor_opensource_display-drivers`,
  commit `ba3acb383f708e9c9b4a297682d8d5ebd508255f`

The exact `13.2.0` and `KERNEL.PLATFORM.1.0.r1` refs were not available in
the public mirror. The selected Android 13.2.1 branches include KONA support;
equivalence to the requested older refs is not asserted.
