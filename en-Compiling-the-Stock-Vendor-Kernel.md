# Compiling the Stock Vendor Kernel

Somewhat counterintuitively, the stock kernel provided by a device manufacturer is often harder to compile successfully than a typical third-party kernel. That said, if you have never flashed a custom ROM, the stock vendor kernel is your safest starting point.

Each section in this page is independent — read only the one that applies to your device.

> **Note**: Stock vendor kernels cannot be built directly through this project without modification. At minimum, either the kernel source or the project configuration must be adapted first.

---

## OPPO / OnePlus / Realme

The three brands under the ``Guangdong Oujia Holdings Co., Ltd.`` maintain their kernel sources under separate GitHub accounts:

| Brand | GitHub Account |
|-------|---------------|
| OnePlus | [oneplusoss](https://github.com/oneplusoss) |
| OPPO | [oppo-source](https://github.com/oppo-source) |
| Realme | [realme-kernel-opensource](https://github.com/realme-kernel-opensource) |

### OPPO Reno 10

**Toolchain**: ZyC Clang 10 + Google AOSP GCC 4.9

#### Step 1: Get the Source Code

This example uses ColorOS 15. Branch naming convention: `oppo/<CPU_codename>_<android_version_letter>_<ColorOS_version>_<device_model>`

**Kernel source**

```bash
git clone -b oppo/sm7325_v_15.0.0_reno10 \
  https://github.com/oppo-source/android_kernel_oppo_sm7325 \
  /home/username/kernel/msm-5.4 --depth 1
```

**Driver source**

```bash
git clone -b oppo/sm7325_v_15.0.0_reno10 \
  https://github.com/oppo-source/android_kernel_modules_and_devicetree_oppo_sm7325 \
  /home/username/kernel_modules --depth 1
```

#### Step 2: Extract the defconfig

Pull `/proc/config.gz` from a rooted device, decompress it, rename the resulting `config` file to `reno10_defconfig`, and place it at:

```
/home/username/kernel/msm-5.4/arch/arm64/configs/reno10_defconfig
```

#### Step 3: Place the Driver Files

```bash
mv /home/username/kernel_modules/vendor /home/username/
mv /home/username/kernel_modules/kernel/msm-5.4/techpack/* \
   /home/username/kernel/msm-5.4/techpack/
```

#### Step 4: Build

```bash
export PATH=/home/username/Clang/bin:$PATH

# Generate .config
make -j$(nproc --all) CC="ccache clang" O=out ARCH=arm64 \
  LD=ld.lld LLVM=1 LLVM_IAS=1 \
  CLANG_TRIPLE=aarch64-linux-gnu- \
  CROSS_COMPILE=/home/username/Gcc/google_gcc_arm64/bin/aarch64-linux-android- \
  CROSS_COMPILE_ARM32=/home/username/Gcc/google_gcc_arm/bin/arm-linux-androideabi- \
  reno10_defconfig

# Full build
make -j$(nproc --all) CC="ccache clang" O=out ARCH=arm64 \
  LD=ld.lld LLVM=1 LLVM_IAS=1 \
  CLANG_TRIPLE=aarch64-linux-gnu- \
  CROSS_COMPILE=/home/username/Gcc/google_gcc_arm64/bin/aarch64-linux-android- \
  CROSS_COMPILE_ARM32=/home/username/Gcc/google_gcc_arm/bin/arm-linux-androideabi-
```

A successful build ends with `OBJCOPY Image`.

---

## Xiaomi / Redmi / POCO

All kernel sources for Xiaomi Group brands are hosted in a single repository:

- [MiCode/Xiaomi_Kernel_OpenSource](https://github.com/MiCode/Xiaomi_Kernel_OpenSource)

### Redmi Note 9 5G

**Toolchain**: Clang r377782b + Google AOSP GCC 4.9

#### Step 1: Get the Source Code

This example uses MIUI 11. Branch naming convention: `<device_codename>-<android_version_letter>-oss`

**Kernel source**

```bash
git clone -b cannon-r-oss \
  https://github.com/MiCode/Xiaomi_Kernel_OpenSource \
  /home/username/cannon-kernel --depth 1
```

**Driver source**

```bash
git clone -b cannon-r-oss \
  https://github.com/MiCode/MTK_kernel_modules \
  /home/username/vendor/mediatek/kernel_modules --depth 1
```

#### Step 2: Confirm the defconfig

Xiaomi kernel sources typically include a complete defconfig. For this device, it is `cannon_user_defconfig` — no manual extraction needed.

#### Step 3: Patch the Drivers

Three known issues must be resolved before building:

---

**Issue 1: `fw_sample.i` not found**

Obtain the file from the community-maintained repository (credit: [@xiaomi-mt6853-devs](https://github.com/xiaomi-mt6853-devs)):

```
https://github.com/xiaomi-mt6853-devs/android_kernel_xiaomi_cannon/blob/lineage-20/drivers/input/touchscreen/fts8719/include/firmware/fw_sample.i
```

Place it at the correct path:

```bash
mkdir -p /home/username/cannon-kernel/drivers/input/touchscreen/fts8719/include/firmware/
cp fw_sample.i /home/username/cannon-kernel/drivers/input/touchscreen/fts8719/include/firmware/
```

---

**Issue 2: Bluetooth and Wi-Fi driver integration fails**

Edit `drivers/misc/mediatek/connectivity/Makefile`.

Replace:

```makefile
ABS_PATH_TO_WMT_DRV      = $(srctree)/../$(PATH_TO_WMT_DRV)
ABS_PATH_TO_WLAN_CHR_DRV = $(srctree)/../$(PATH_TO_WLAN_CHR_DRV)
ABS_PATH_TO_WLAN_DRV     = $(srctree)/../$(PATH_TO_WLAN_DRV)
...
$(shell ln -s $(ABS_PATH_TO_WMT_DRV)      $(srctree)/$(src)/wmt_drv)
$(shell ln -s $(ABS_PATH_TO_WLAN_CHR_DRV) $(srctree)/$(src)/wmt_chrdev_wifi)
$(shell ln -s $(ABS_PATH_TO_WLAN_DRV)     $(srctree)/$(src)/wlan_drv_gen4m)
...
# For BT built-in mode start @{
# ifneq (,$(filter $(CONFIG_MTK_COMBO_CHIP), "CONSYS_6885"))
#     PATH_TO_BT_DRV       = vendor/mediatek/kernel_modules/connectivity/bt/mt66xx/connac2
#     ...
# endif
# ABS_PATH_TO_BT_DRV       = $(srctree)/../$(PATH_TO_BT_DRV)
# $(shell unlink $(srctree)/$(src)/bt)
# $(shell ln -s $(ABS_PATH_TO_BT_DRV)      $(srctree)/$(src)/bt)
# obj-y += bt/
# @} For BT built-in mode end
```

With:

```makefile
ABS_PATH_TO_WMT_DRV      = $(abspath $(srctree)/../$(PATH_TO_WMT_DRV))
ABS_PATH_TO_WLAN_CHR_DRV = $(abspath $(srctree)/../$(PATH_TO_WLAN_CHR_DRV))
ABS_PATH_TO_WLAN_DRV     = $(abspath $(srctree)/../$(PATH_TO_WLAN_DRV))
...
$(shell ln -snf $(ABS_PATH_TO_WMT_DRV)      $(srctree)/$(src)/wmt_drv)
$(shell ln -snf $(ABS_PATH_TO_WLAN_CHR_DRV) $(srctree)/$(src)/wmt_chrdev_wifi)
$(shell ln -snf $(ABS_PATH_TO_WLAN_DRV)     $(srctree)/$(src)/wlan_drv_gen4m)
...
PATH_TO_BT_DRV       = vendor/mediatek/kernel_modules/connectivity/bt/mt66xx/legacy
ABS_PATH_TO_BT_DRV   = $(abspath $(srctree)/../$(PATH_TO_BT_DRV))
$(shell unlink $(srctree)/$(src)/bt)
$(shell ln -snf $(ABS_PATH_TO_BT_DRV)       $(srctree)/$(src)/bt)
obj-y += bt/
```

> Key changes: wrap `$(srctree)` references with `$(abspath ...)` for reliable path resolution; change `ln -s` to `ln -snf` to avoid errors when symlinks already exist; uncomment and enable the Bluetooth driver section.

---

**Issue 3: `fw_entry` multiply defined**

Edit the following file:

```
drivers/misc/mediatek/connectivity/wlan_drv_gen4m/os/linux/gl_kal.c
```

Perform a global find-and-replace: replace every occurrence of `fw_entry` with `fw_entry_wlan`.

---

#### Step 4: Build

```bash
export PATH=/home/username/Clang/bin:$PATH

# Generate .config
make -j$(nproc --all) CC="ccache clang" O=out ARCH=arm64 \
  LD=ld.lld \
  CLANG_TRIPLE=aarch64-linux-gnu- \
  CROSS_COMPILE=/home/username/Gcc/google_gcc_arm64/bin/aarch64-linux-android- \
  CROSS_COMPILE_ARM32=/home/username/Gcc/google_gcc_arm/bin/arm-linux-androideabi- \
  cannon_user_defconfig

# Full build
make -j$(nproc --all) CC="ccache clang" O=out ARCH=arm64 \
  LD=ld.lld \
  CLANG_TRIPLE=aarch64-linux-gnu- \
  CROSS_COMPILE=/home/username/Gcc/google_gcc_arm64/bin/aarch64-linux-android- \
  CROSS_COMPILE_ARM32=/home/username/Gcc/google_gcc_arm/bin/arm-linux-androideabi-
```

A successful build ends with `CAT Image.gz-dtb`.
