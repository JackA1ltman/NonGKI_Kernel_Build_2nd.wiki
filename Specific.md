## Specific Preparations

  * **Patience and Time**
      * If you've compiled a kernel locally before, this might not take too long, but we still recommend setting aside some time.
  * **A Sharp Mind**
      * No matter what we do, we can't completely eliminate the effort required to use the project or prevent all compilation errors.
  * **An environment where you can execute Git**
      * A PC or even a phone with Termux (not recommended, as we don't support compilation on ARM64, and compilation under Proot is more common but less effective).
      * We recommend working on Linux, as this also means you'll be able to complete kernel compilation successfully.
  * **A successfully compiled kernel, along with its source code address and branch**
      * We do not provide technical support for users who have never compiled a kernel locally.

-----

## Forking

Our project is divided into three branches:

  * **mainline**: This is our primary maintenance branch, where we regularly update kernels. For your own use, you should copy and run `build-sample.yml` here.
  * **sample**: This branch contains the examples, including the `build-sample.yml` you will need.

Now that you understand the branches, here is a detailed explanation of the directory structure:

  * **NonGKI\_Kernel\_Build**
      * `.github/workflows`
      * `Patches`
      * `Bin`

Here's a breakdown of the directories:

  * **Patches**

      * Contains common patches, including but not limited to:
      * **`backport_patches.sh`**: Backport patches.
      * **`normal_patches.sh`**: Regular patches.
      * **`syscall_hook_patches.sh`**: Syscall hook patches.
      * **`ReKernel/`**: Contains `rekernel-X.X.patch` to add [[Re:Kernel](https://github.com/Sakion-Team/Re-Kernel)](https://github.com/Sakion-Team/Re-Kernel) to the kernel.
      * **`Patch/`**:
          * **`backport_kernel_read_and_kernel_write_to_ksu.patch`**: Used for backporting to kernels 4.9 and older.
          * **`fix_kpm.patch`**: Fixes compilation errors caused by the [["stack frame" overflow vulnerability](https://www.google.com/search?q=https://github.com/SukiSU-Ultra/SukiSU-Ultra/issues/141)](https://www.google.com/search?q=https://github.com/SukiSU-Ultra/SukiSU-Ultra/issues/141).
          * **`set_memory_to_49_and_low.patch`**: A patch used for kernels 4.9 and older to adapt to KPM (SukiSU-Ultra).
          * **`susfs_upgrade_to_XXX.patch`**: Used to gradually update SuSFS to the latest version.

  * **Bin**

      * **`check_error.sh`**: Used with `BUILD_DEBUGGER` to detect compilation errors and provide suggestions.
      * **`curlx.sh`**: A more detailed `curl` command call, from [[@yu13140](https://github.com/yu13140)](https://github.com/yu13140).
      * **`found_gcc.sh`**: Automates the parsing of GCC prefixes.
      * **`pack_error_files.sh`**: Used to package all relevant error files from `error.log` and upload them, in conjunction with `BUILD_DEBUGGER`.

  * **.github/workflows**

      * The main topic of this tutorial.
      * The workflow used by GitHub Actions.
      * **Steps**:
          * **`build-env`**: Initializes the compilation environment.
          * **`build-ready`**: Fetches AK3, KernelSU, the kernel itself, and so on.
          * **`patch-no-kprobe`**: Manually patches the kernel.
          * **`patch-susfs`**: Enables SuSFS on the kernel.
          * **`patch-rekernel`**: Enables Re:Kernel on the kernel.
          * **`build-process`**: Executes the core compilation steps.
          * **`pack-process`**: Package into a flashable image or anykernel3.
          * **`upload-files`**: Uploads the final compilation results.
      * **`build-release.yml`**: Controls the compilation and release.
      * **`build-kernel.yml`**: Compiles a list of pending YAML files, working with the former.
      * **`build-sample.yml`**: Found in the `sample` branch, this is the core file you'll need for compilation.

-----

## Copying and Modifying

We need to modify `build-sample.yml`. Here's how to name it properly for standardization: `build-<device_brand>-<device_model>-<kernel_supported_os>-<kernel_supported_android_version>-<kernel_name>.yml`. The kernel name isn't always necessary and depends on whether your kernel is special.

Open `build-sample.yml`.

Here are the device and kernel variables:

  * **`DEVICE_NAME`**: Full device name, format: `device_brand_model_region`

  * **`DEVICE_CODENAME`**: Device codename.

  * **`CUSTOM_CMDS`**: Usually specifies the compiler/alternative compiler to be used.

  * **`EXTRA_CMDS`**: Typically used for custom parameters required by the compiler.

  * **`KERNEL_SOURCE`**: The location of the kernel source code.

  * **`KERNEL_BRANCH`**: The required branch of the kernel source code.

  * **`CLANG_SOURCE`**: The location of Clang. Supports `git`, `tar.gz`, `tar.xz`, `zip`, and `antman`.

  * **`CLANG_BRANCH`**: The required Clang branch, only if it's a Git repository.

  * **`GCC_GNU`**: If your kernel requires GCC but not a custom one, you can enable this option (`true` or `false`) to use the system-provided GNU-GCC.

  * **`GCC_XX_SOURCE`**: The location of GCC. If you have an ARMV7A device, only fill in `GCC_32`. Supports `git`, `tar.gz`, `tar.xz`, and `zip`.

  * **`GCC_XX_BRANCH`**: The required GCC branch, only if it's a Git repository.

  * **`DEFCONFIG_SOURCE`**: If you need a custom DEFCONFIG file, you can provide its download URL.

  * **`DEFCONFIG_NAME`**: Regardless of whether it's custom, you must provide the necessary DEFCONFIG file for compilation. The usual format is: `device_defconfig`, `vendor/device_defconfig`.

  * **`DEFCONFIG_ORIGIN_IMAGE`**: If you don't need the DEFCONFIG that comes with the kernel source and can't provide a custom one, you can get it by unpacking the `Image` file you have (`Image.gz` and `Image.gz-dtb` need to be unzipped and uploaded manually) or use it to enable the MKBOOTIMG packaging method by filling in `BOOT.img`.

  * **`DEFCONFIG_FROM_BOOT`**: When `FROM_BOOT` is enabled, you can obtain the DEFCONFIG from the provided `BOOT.img`.

  * **`KERNELSU_SOURCE`**: You can specify the source of KernelSU. Normally this is `setup.sh`, but if needed, you can enable a manual installation method, in which case the source will be a Git repository.

  * **`KERNELSU_BRANCH`**: Provide the branch of KernelSU.

  * **`KERNELSU_NAME`**: ~~Some KernelSU branches have different names, so you need to fill in the correct name. The default is `KernelSU`.~~
  
  * **`KERNELSU_AUTO_GET`**: If `true`, it will automatically select the KernelSU that meets the requirements from the three optional forks.
  
  * **`KERNELSU_AUTO_FORK`**: You can choose from three options: magic, rsuntk, next, wild, and sukisu.

  * **`SUSFS_ENABLE`**: Whether to enable SuSFS during compilation (`true` or `false`).

  * **`SUSFS_FIXED`**: Whether to enable SuSFS error patching, generally for secondary fixes after compilation errors occur. If this is `true` and **`PATCHES_SOURCE`** and **`PATCHES_BRANCH`** are incorrect, it will cause an error.

  * **`SUSFS_UPDATE`**: Whether to perform the operation to update SuSFS to v1.5.7 (`true` or `false`).

  * **`AK3_SOURCE`**: The location of Anykernel3. Only a Git repository is supported.

  * **`AK3_BRANCH`**: The required branch of Anykernel3.

  * **`NEED_DTBO`**: If your kernel doesn't provide `dtbo.img`, and your device has A/B partitions with a dtbo partition, you can enable this option (`true`). The default is `false`. Reference: [https://review.lineageos.org/c/LineageOS/android\_kernel\_xiaomi\_gauguin/+/372909/2](https://review.lineageos.org/c/LineageOS/android_kernel_xiaomi_gauguin/+/372909/2)

  * **`NEED_SAFE_DTBO`**: After enabling the previous option, you can enable this one for a safer method of generating `dtbo.img`.

  * **`ROM_TEXT`**: The title used for uploading the file after successful compilation, declaring the compatible ROM. Format: `System_a(Android_version_number)`.

Here are other variables:

  * **`PYTHON_VERSION`**: The default `python` command in Ubuntu is Python 3, but Python 2 is still needed sometimes, so this variable is added. You can fill in **`2`** or **`3`**. If you just need to install Python 2 without changing the default Python, you can add `PYTHON=/usr/bin/python2` to **`EXTRA_CMDS`** to force Python 2 to be used for compilation.

  * **`PACK_METHOD`**: The packaging method. Options are **`MKBOOTIMG`** and [**[Anykernel3](https://github.com/osm0sis/AnyKernel3)**](https://github.com/osm0sis/AnyKernel3). The default is Anykernel3.

  * **`KERNELSU_METHOD`**: The method for embedding KernelSU:

      * Normally, using the **`shell`** method is sufficient.
      * If you've provided a source other than `setup.sh`, or if that method causes an error, change it to **`manual`**. While `manual` is a manual installation, it doesn't require the maintainer to modify anything. Note that this mode only works with a Git repository source.
      * If your kernel already has KernelSU and you want to replace it, you can use **`only`**. This will only execute the `git` command without patching.

  * **`PATCHES_SOURCE`**: Manual patching is often required for SuSFS. This is where you enter the GitHub project URL where your patches are stored. If you're not using SuSFS, you don't need to fill this in. You can refer to my Git project for patching.

  * **`PATCHES_BRANCH`**: The required branch of the patch project, usually `main`.

  * **`SUSFS_FOLDER_FIXED`**: The sub-directory in your project for secondary SuSFS patches. Leave it blank if there isn't one.

  * **`SUSFS_155_FIXED`**: The name of your patch for the 1.5.5 version, e.g., `patch1,patch2`. Do not include the `.patch` suffix.

  * **`SUSFS_LATEST_FIXED`**: Same as above, but for the latest version, 1.5.7-1.5.10. You are allowed to fill in both, neither, or just one.

  * **`REKERNEL_ENABLE`**: If you believe your device can run [[Re:Kernel](https://github.com/Sakion-Team/Re-Kernel)](https://github.com/Sakion-Team/Re-Kernel) and you need it, you can enable this option (`true` or `false`).

  * **`HOOK_METHOD`**: We provide two ways to manually patch KernelSU:

      * **`normal`**: The most common patching method. It generally works without issues and is suitable for devices with a kernel version ≥ 3.18 (ARM64).
      * **`syscall`**: The latest minimalist patching method. It seems to improve stealth but might have ISO compilation standard issues with older Clang versions. It now supports all kernels with a minimum version of 3.4. For kernels with a **version ≤ 4.9**, it will automatically execute patches for `kernel_write` and `kernel_read`, but secondary patching may be required. For newer kernels, this is not an issue.
        * We don't recommend using **syscall** for kernels from **4.4-3.18**. This is because they might severely lack certain functions, which would prevent `kernel_write` and `kernel_read` from being patched as planned. Therefore, for **syscall**, I suggest using it for kernels from **5.4-4.9** and **3.4-3.10**.
      * **`tracepoint`**: It is created by ShirkNeko, the author of SukiSU-Ultra, based on Syscall Hook version 1.4. It further minimizes the patch size and is currently confirmed to support kernel versions between 3.18 and 5.4. However, please note that it currently `only supports SukiSU-Ultra`. (`Warning!` Enabling this patch may introduce additional patching scenarios!)

  * **`HOOK_OLDER`**: If you need the `syscall` patch but your device or KernelSU doesn't support the latest version, you can enable this option for the 1.4 version of `syscall`.

  * **`KPM_ENABLE`**: Enables compilation support for KPM in SukiSU-Ultra. This is an experimental feature, so use it with caution.

  * **`KPM_FIX`**: ~~The current KPM feature might have a [["stack frame" overflow vulnerability](https://www.google.com/search?q=https://github.com/SukiSU-Ultra/SukiSU-Ultra/issues/141)](https://www.google.com/search?q=https://github.com/SukiSU-Ultra/SukiSU-Ultra/issues/141) that causes compilation to fail. If you encounter this issue, enable this option.~~

  * **`KPM_PATCH_SOURCE`**: You typically don't need to provide a binary download link for the patch yourself unless you have a specific need.

  * **`BASEBAND_GUARD_ENABLE`**: Baseband Guard is used to prevent the risk of important partitions (such as the baseband) being formatted. Enabling this option will automatically inject it into the kernel during compilation.
  
  * **`BASEBAND_GUARD_BOOT`**: After enabling this option, your kernel cannot be modified once the system has started, including but not limited to flashing via KernelFlasher or AnyKernel3. You will only be able to flash the kernel through fastboot or recovery.
  
  * **`GENERATE_DTB`**: If your kernel needs a DTB file (not `.dtb`, `.dts`, or `.dtsi`) after compilation, you can enable this option to automatically perform the DTB generation step.

  * **`GENERATE_CHIP`**: Sets the corresponding device CPU and provides it to the DTB and KPM functions for identification. `qcom` and `mediatek` are typically supported, but we are unsure about other CPUs.

  * **`BUILD_DEBUGGER`**: Use this option to get a report when an error occurs. It currently provides output for patch `rej` files and a basic analysis of compilation errors. You can look forward to future updates for more features.

  * **`SKIP_PATCH`**: When the `DEBUGGER` is enabled, you can enable this option if you want to display error file information without affecting the compilation process.

  * **`BUILD_OTHER_CONFIG`**: If you need to merge other `.config` files from the kernel source, you can enable this option.

  * **`MERGE_CONFIG_FILES`**: Fill in the `.config` files you need to merge here, for example, `vendor/debugfs.debug,vendor/xiaomi.config`, and so on. The `.config` suffix is required.

  * **`FREE_MORE_SPACE`**: If you think the current space is insufficient, you can enable this option to free up more space. By default, you get about 88GB of space. Enabling this option provides 102GB, but the execution time will increase by 1-2 minutes (only for the default YAML; Arch Linux or Ubuntu 20.04 only get 14-20GB of space).

-----

## Details

You might also need to modify **`runs-on`**, which is the system you're running on. It supports `ubuntu-latest` and `ubuntu-22.04`.

However, if you've enabled a **`container`**, you'll need `ubuntu-latest`.

The `container` supports `ubuntu:focal` and `archlinux:latest`.

**Extra Kernel Options**

  * Some kernels require more settings during compilation.
  * Many additional options can be added here, including but not limited to extra patches.
