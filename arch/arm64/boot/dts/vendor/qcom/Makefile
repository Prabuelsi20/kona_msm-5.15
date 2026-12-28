# add-overlay defines the target with following naming convention:
# <base>-<board>-dtbs = base.dtb board.dtbo
#
# Combined dtb target is also generated using the fdt_overlay tool.
# dtb-y += <base>-<board>.dtb

add-overlays = $(foreach o,$1,$(foreach b,$2,$(eval $(basename $b)-$(basename $o)-dtbs = $b $o) $(basename $b)-$(basename $o).dtb))

# kalama-dtb-y is list of DTBs to install when doing non-overlay build
# kalama-overlays-dtb-y is list of DTBs and DTBOs to install when doing overlay-supported build
# see DTB_TYPES from scripts/Makefile.dtbinst and install_dtbs from build.config.msm.common
# RofikKernel: Poco F3 (alioth / SM8250 / kona) minimal boot build
# Build base DTB and board DTBO separately
ifneq ($(CONFIG_ARCH_QTI_VM), y)

dtb-$(CONFIG_ARCH_KONA) += kona-v2.1.dtb

dtbo-$(CONFIG_ARCH_KONA) += alioth-sm8250-overlay.dtbo
alioth-sm8250-overlay.dtbo-base := kona-v2.1.dtb

endif

always-y        := $(dtb-y) $(dtbo-y)
subdir-y        := $(dts-dirs)
clean-files     := *.dtb *.dtbo
