# ArmDTPlatform

ARM device-tree platform expert. Publishes CPU nubs and every `arm-io` child from the ADT.

This tree is the 16 KiB catalog snapshot used by the OnePlus 8T ports. Sources match [UniXNU/ArmDTPlatform](https://github.com/UniXNU/ArmDTPlatform) at `417ff95d6a6e8607ddea9309ec45c3bfd4a67c60`, the revision pinned by `unixnu-kebab` and `unixnu-kebab-ios16`. Landed files keep the official names `ArmDTPlatform.cpp` and `Info.plist`. Official `main` is a later tree with clock registration, USB power-parent handling, `ArmDTPowerTree.h`, and `Test/`. This snapshot stays at the 16K catalog pin.

The kebab trees fetch this catalog component. `unixnu-kebab` and `unixnu-kebab-ios16` build it with `CONFIG_XNU_ARM_DT_PLATFORM=y`. The 16K `kebab-ios16-gpu` `orig-display-migration` tree currently builds in-tree `KebabPlatformExpert` with `CONFIG_XNU_ARM_DT_PLATFORM=n`.

Build: `build-arm-driver.py ArmDTPlatform` produces `build/armdt-platform/libArmDTPlatform.a`. The driver requires `/cpus`, `/arm-io`, `/defaults`, `/options`, and a CHRP NVRAM proxy under `/chosen`.

Build and interface details: [documentation](https://unixnu.com/drivers/arm-dt-platform). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).
