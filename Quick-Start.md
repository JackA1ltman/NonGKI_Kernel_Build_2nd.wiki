We are now officially beginning our automated compilation journey.

This section is a highly simplified quick guide. If you need more detailed information, please check the corresponding tutorials in the directory.

---

### Preparation
You'll need:
* Patience and time
* A sharp mind
* Preferably a computer
* A kernel that you have already successfully compiled locally

---

### Creation
You need to fork the entire project, not just the "mainline" branch.

After forking the project, you should first familiarize yourself with the structure:
* **NonGKI_Kernel_Build**
    * `.github/workflows`
    * `Patches`
    * `Bin`

Here's what each directory contains:
* **`Patches`**: Contains common patches, including but not limited to:
    * Backport patches: `backport_patches.sh`
    * Syscall hook patches: `syscall_hook_patches.sh`
* **`Bin`**: Contains the scripts needed for the project to make specific determinations or perform certain tasks.
* **`.github/workflows`**: The main focus of this tutorial, containing the workflows used by GitHub Actions.

---

### Copy and Compile
You need to copy `build-sample.yml` from the `sample` branch and rename it to something like `build-xiaomi-10-miui12-a11.yml`.

Then, open this file with a tool like VSCode or Zed.

For users who have forked the project for personal compilation, you don't need to worry about all the variables. You mainly need to modify the following:

* **`name`**: Fill in a title to easily distinguish it.
* **`EXTRA_CMDS`**: Change this to your desired compilation options.
* **`KERNEL_SOURCE`** and **`KERNEL_BRANCH`**: Corresponds to your kernel source.
* **`CLANG`** and **`GCC`**:
    * If you need Clang, fill in `CLANG_SOURCE`. We support multiple formats, so it doesn't have to be a Git repository; it can also be a compressed file. Thus, `CLANG_BRANCH` can be left blank.
    * The same applies to GCC.
    * Proton Clang doesn't require GCC information, but it's best to use a Git repository format.
    * Alternatively, you can use GNU GCC.
* **`DEFCONFIG_NAME`**: Fill in the name of your defconfig.
* **`KERNELSU_SOURCE`** and **`KERNELSU_BRANCH`**: You can fill in the branch version.
* **`SUSFS_ENABLE`** and **`SUSFS_UPDATE`**: This depends on whether you need SuSFS. You can choose version 1.5.5 or the latest version.
    * If you need to patch your own patches (in `xx.patch` format), enable `SUSFS_FIXED`.
    * **`PATCHES_SOURCE`**: If you enable patches, you need to fill in your project's address in the format `gooder123/NonGKI_Patcher`.
    * **`PATCHES_BRANCH`**: The branch name, filled in the same way.
    * **`SUSFS_FOLDER_FIXED`**: The sub-directory in your project where your patches are located. Leave it blank if there is no sub-directory.
    * **`SUSFS_155_FIXED`**: If you need to patch for the 1.5.5 period, fill this in with the format `patch1,patch2`. Do not include the `.patch` extension.
    * **`SUSFS_151X_FIXED`**: If you need to patch for the 1.5.1X (1.5.11-1.5.12) period, fill this in with the format `patch1,patch2`. Do not include the `.patch` extension.
    * **`SUSFS_LATEST_FIXED`**: If you need to patch the latest version, fill this in with the same format as above. You are allowed to fill in both, neither, or just one.
* **`PYTHON_VERSION`**: You can set it to `2` or `3` if needed, but `2` currently only supports Ubuntu 20.04-22.04.
* **`HOOK_METHOD`**: Depends on whether you use `normal` (the manual patching officially provided by KernelSU) or `syscall`.
    * **`tracepoint`** It is created by ShirkNeko, the author of SukiSU-Ultra, based on Syscall Hook version 1.4. It further minimizes the patch size and is currently confirmed to support kernel versions between 3.18 and 5.4. However, please note that it currently `only supports SukiSU-Ultra`. (`Warning!` Enabling this patch may introduce additional patching scenarios!)
    * **`HOOK_OLDER`**: If you need the 1.4 version of syscall, you can enable this option.
* **`BUILD_OTHER_CONFIG`**: If your kernel separates defconfig and `.config`, meaning you need to merge the defconfig, enable this option.
    * **`MERGE_CONFIG_FILES`**: The format is `vendor/debugfs.config,vendor/lahaina_QGKI.config`. If the files are not in a second-level or other sub-directory, you can simply fill in the `.config` file directly, but be sure to include the `.config` suffix.
* **`runs-on`**: Set the system you want to compile on. The default is **Ubuntu 24.04**, but you can set it to **Ubuntu 22.04**.
    * To use **Ubuntu 20.04** or **Arch Linux**:
        * Set `runs-on` to `ubuntu-latest`.
        * Set `container` to `ubuntu:focal` or `archlinux:latest`.

Go back to **Actions**, find your device, and start the compilation.

---

### Results
Your compiled files will appear under **Artifacts** below the workflow execution.

The compiled files are nested twice in a compressed archive, so you will need to decompress them at least once.
