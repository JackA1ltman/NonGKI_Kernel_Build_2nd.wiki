# Embedding KernelSU & Patching SuSFS

Before pushing a kernel to the automated Action pipeline, it is usually a good idea to verify that KernelSU and SuSFS work correctly with a local build first.

**SuSFS** is a kernel module developed by simonpunk (GitLab). It provides several concealment features including mount information hiding, AVC audit log suppression, and kernel version spoofing. Because it is applied as a kernel patch rather than a loadable module, it must be integrated manually using patch scripts.

This guide uses **ReSukiSU** and the **Xiaomi Mix2s kernel (evox_mix2s_a15)** as the working example.

---

## Part 1 — Embedding KernelSU

### Step 1: Check for and Clean an Existing KernelSU Installation

Before embedding, verify whether KernelSU is already present in the kernel source:

- A folder named `KernelSU` exists at the source root, or
- `fs/exec.c` contains references to `CONFIG_KSU`

If either condition is true, clean the existing installation first:

```bash
cp NonGKI_Kernel_Build_2nd/bin/clean_hook.sh Kernel/evox_mix2s_a15/
cd Kernel/evox_mix2s_a15/
bash clean_hook.sh
```

### Step 2: Embed KernelSU

Go to the [ReSukiSU repository](https://github.com/ReSukiSU/ReSukiSU), navigate to the `kernel/` folder, open `setup.sh`, click the **Raw** button in the top-right corner, and copy the URL.

```bash
cd Kernel/evox_mix2s_a15/
curl -LSs "<setup.sh raw URL>" | bash -s <branch-name>
```

Alternatively, download `setup.sh` manually, copy it into the kernel source directory, and run:

```bash
bash setup.sh <branch-name>
```

### Step 3: Update the defconfig

Open the defconfig file (in this example: `arch/arm64/configs/vendor/mi845_defconfig`) and append the following lines at the end:

```
CONFIG_KSU=y
CONFIG_KSU_MANUAL_HOOK=y
```

> ReSukiSU supports automatic hook patching — feel free to explore that option. It is not covered here.

### Step 4: Apply the Manual Hook Patch

Two patch scripts are available — choose based on your setup:

| Script | When to use |
|--------|-------------|
| `syscall_hook_patches.sh` | KernelSU **without** SuSFS |
| `susfs_inline_hook_patches.sh` | KernelSU **with** SuSFS |

This section covers the KernelSU-only case, so use `syscall_hook_patches.sh`. If you plan to add SuSFS, use `susfs_inline_hook_patches.sh` instead (see Part 2).

```bash
cp NonGKI_Kernel_Build_2nd/Patches/syscall_hook_patches.sh Kernel/evox_mix2s_a15/
cp NonGKI_Kernel_Build_2nd/Patches/backport_patches.sh Kernel/evox_mix2s_a15/
cd Kernel/evox_mix2s_a15/
bash syscall_hook_patches.sh
bash backport_patches.sh
```

The two scripts can be run in either order: `syscall_hook_patches.sh` injects the hook points, and `backport_patches.sh` backports certain kernel functions.

> **Important**: Both scripts contain detection logic that checks for KernelSU. Always complete **Step 2** before running the scripts.

### Step 5: Build

Follow the same steps described in the [Compiling the Kernel](en-Compiling-the-Kernel) page.

---

## Part 2 — Applying the SuSFS Patch

> Due to the highly fragmented nature of Non-GKI kernels, there is no guarantee that SuSFS will work out of the box on every device. The compatibility patches provided here are based on simonpunk's original code and cannot cover every possible situation.

### Step 1: Apply the SuSFS Patch File

First, confirm your kernel version.

```
VERSION = 4
PATCHLEVEL = 9
```

The naming convention follows the format VERSION.PATCHLEVEL; in this case, it would be 4.9.  

If unsure, check the first two lines of the `Makefile` in the kernel source root.

```bash
cp NonGKI_Kernel_Build_2nd/Patches/Patch/susfs_patch_to_<version>.patch Kernel/evox_mix2s_a15/
cd Kernel/evox_mix2s_a15/
patch -p1 < susfs_patch_to_4.9.patch
```

If the patch applies cleanly with no `.rej` files, skip ahead to [Part 5 — Build](#part-5--build).

If you see errors like the following, manual patching is required:

```
X out of X hunk FAILED -- saving rejects to file XXX/XXX.c.rej
```

### Step 2: Prepare for Manual Patching

Back up the kernel source directory before making any changes:

```bash
cp -r Kernel/evox_mix2s_a15 Kernel/evox_mix2s_a15_bak
cd Kernel/evox_mix2s_a15
```

Using `1 out of 1 hunk FAILED -- saving rejects to file kernel/sys.c.rej` as our example, we need to work with both `kernel/sys.c` and `kernel/sys.c.rej`.

Open both files side by side in your preferred editor:

- **KDE users**: Kate is recommended
- **General**: Zed, VSCode, Fresh Editor, etc.

```bash
kate kernel/sys.c.rej kernel/sys.c
```

---

## Part 3 — Manual Patching in Detail

### Understanding the .rej File

A `.rej` file uses the standard patch format and records the **hunks that failed to apply automatically** — usually because the surrounding context in the target file does not match what the patch expected.

Example `kernel/sys.c.rej`:

```diff
--- kernel/sys.c
+++ kernel/sys.c
@@ -1240,12 +1240,18 @@ static int override_release(char __user *release, size_t len)
 	return ret;
 }
 
+#ifdef CONFIG_KSU_SUSFS_SPOOF_UNAME
+extern void susfs_spoof_uname(struct new_utsname* tmp);
+#endif
 SYSCALL_DEFINE1(newuname, struct new_utsname __user *, name)
 {
 	struct new_utsname tmp;
 
 	down_read(&uts_sem);
 	memcpy(&tmp, utsname(), sizeof(tmp));
+#ifdef CONFIG_KSU_SUSFS_SPOOF_UNAME
+	susfs_spoof_uname(&tmp);
+#endif
 	up_read(&uts_sem);
```

Lines beginning with `+` are the **new code that needs to be inserted manually**. The remaining lines are context used to locate where the insertion should go.

### How to Locate the Insertion Point

- Search for a **unique function name** first — `SYSCALL_DEFINE1(newuname, ...)` is almost always unique in the file
- If multiple functions share the same name, the full parameter list narrows it down further
- If still unclear, search for a distinctive nearby code fragment such as `if (copy_to_user(name, &tmp, sizeof(tmp)))`
- Be flexible — exact context match is not required

### Worked Example

The actual `kernel/sys.c` in this example looks like this:

```c
SYSCALL_DEFINE1(newuname, struct new_utsname __user *, name)
{
	struct new_utsname tmp;

	down_read(&uts_sem);
	memcpy(&tmp, utsname(), sizeof(tmp));
	if (current_uid().val == 0 &&
		(!strncmp(current->comm, "bpfloader", 9) ||
	    !strncmp(current->comm, "netbpfload", 10) ||
	    !strncmp(current->comm, "netd", 4) ||
	    !strncmp(current->comm, "uprobestats", 11))) {
		strcpy(tmp.release, "5.10.240");
		pr_debug("fake uname: %s release=%s\n",
			 current->comm, tmp.release);
	}
	up_read(&uts_sem);
	...
}
```

> This example is from a 4.19 kernel which includes extra BPF spoofing code — that is what disrupted the automatic patching.

**First insertion** — add the extern declaration before the function definition (straightforward, position is unambiguous):

```c
#ifdef CONFIG_KSU_SUSFS_SPOOF_UNAME
extern void susfs_spoof_uname(struct new_utsname* tmp);
#endif
SYSCALL_DEFINE1(newuname, struct new_utsname __user *, name)
{
	...
}
```

**Second insertion** — insert the function call after `memcpy`. Ignore the extra BPF block; just find the nearest matching anchor point and insert after `memcpy`:

After patching, the result looks like this:

```c
SYSCALL_DEFINE1(newuname, struct new_utsname __user *, name)
{
	struct new_utsname tmp;

	down_read(&uts_sem);
	memcpy(&tmp, utsname(), sizeof(tmp));
#ifdef CONFIG_KSU_SUSFS_SPOOF_UNAME
	susfs_spoof_uname(&tmp);
#endif
	if (current_uid().val == 0 &&
		(!strncmp(current->comm, "bpfloader", 9) ||
	    !strncmp(current->comm, "netbpfload", 10) ||
	    !strncmp(current->comm, "netd", 4) ||
	    !strncmp(current->comm, "uprobestats", 11))) {
		strcpy(tmp.release, "5.10.240");
		pr_debug("fake uname: %s release=%s\n",
			 current->comm, tmp.release);
	}
	up_read(&uts_sem);
	...
}
```

Apply the same approach to all remaining `.rej` files.

---

## Part 4 — Creating a Secondary Patch

If you need a reusable patch file for the automated Action pipeline, generate a diff against the backup:

```bash
git diff -u Kernel/evox_mix2s_a15_bak Kernel/evox_mix2s_a15 > susfs_fixed.patch
```

Open `susfs_fixed.patch`. It may look like this:

```diff
diff --git a/evox_mix2s_a15_bak/.git/index b/evox_mix2s_a15/.git/index
index 48cdcb2..bf7b3e7 100644
Binary files a/evox_mix2s_a15_bak/.git/index and b/evox_mix2s_a15/.git/index differ
diff --git a/evox_mix2s_a15_bak/kernel/sys.c b/evox_mix2s_a15/kernel/sys.c
index cdb8b16..3b26985 100644
--- a/evox_mix2s_a15_bak/kernel/sys.c
+++ b/evox_mix2s_a15/kernel/sys.c
@@ -1240,12 +1240,18 @@ ...
```

Two edits are required:

**Edit 1** — Delete the first three lines (the `.git/index` binary diff entry — it serves no purpose here):

```diff
diff --git a/evox_mix2s_a15_bak/kernel/sys.c b/evox_mix2s_a15/kernel/sys.c
index cdb8b16..3b26985 100644
--- a/evox_mix2s_a15_bak/kernel/sys.c
+++ b/evox_mix2s_a15/kernel/sys.c
@@ -1240,12 +1240,18 @@ ...
```

**Edit 2** — Strip the directory prefixes from all paths. Remove `/evox_mix2s_a15_bak` and `/evox_mix2s_a15` from every `a/` and `b/` path so they are relative to the kernel source root:

```diff
diff --git a/kernel/sys.c b/kernel/sys.c
index cdb8b16..3b26985 100644
--- a/kernel/sys.c
+++ b/kernel/sys.c
@@ -1240,12 +1240,18 @@ ...
```

`susfs_fixed.patch` is now ready for use in the Action automated pipeline.

Finally, remove the backup directory:

```bash
rm -rf Kernel/evox_mix2s_a15_bak
```

---

## Part 5 — Build

Before compiling, append the following SuSFS config entries to the defconfig file:

```
CONFIG_KSU_SUSFS=y
CONFIG_KSU_SUSFS_SUS_PATH=y
CONFIG_KSU_SUSFS_SUS_MOUNT=y
CONFIG_KSU_SUSFS_SUS_KSTAT=y
CONFIG_KSU_SUSFS_SPOOF_UNAME=y
CONFIG_KSU_SUSFS_ENABLE_LOG=y
CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS=y
CONFIG_KSU_SUSFS_SPOOF_CMDLINE_OR_BOOTCONFIG=y
CONFIG_KSU_SUSFS_OPEN_REDIRECT=y
CONFIG_KSU_SUSFS_SUS_MAP=y
```

Then follow the same build steps described in [Compiling the Kernel](en-Compiling-the-Kernel).

---

## Part 6 — Ambiguous SuSFS Patch Hunks
 
Some hunks require flexible judgement rather than mechanical application of what the patch file specifies. This section documents known cases where the correct fix depends on the kernel version.
 
### `security/selinux/avc.c`
 
Locate the `rc = security_sid_to_context(...)` call and identify which parameter form is present. Choose the matching fix below.
 
---
 
#### Form 1: `(tsid, &scontext, &scontext_len)`
 
**Common in**: Kernel 4.9
 
The `state` parameter is absent, so no `sad` variable declaration is needed. Insert the following block at the appropriate location:
 
```c
if (unlikely(tsid == susfs_ksu_sid && READ_ONCE(susfs_is_avc_log_spoofing_enabled))) {
	if (rc)
		audit_log_format(ab, " tsid=%d", susfs_priv_app_sid);
	else
		audit_log_format(ab, " tcontext=%s", "u:r:priv_app:s0:c512,c768");
	goto bypass_orig_flow;
}
```
 
---
 
#### Form 2: `(state, tsid, &scontext, &scontext_len)`
 
**Common in**: Kernels 4.14 — 4.19
 
An incomplete `state` parameter is present, so a `sad` variable must be declared manually.
 
**Step 1** — Add the declaration below `u32 scontext_len;`:
 
```c
	u32 scontext_len;
#ifdef CONFIG_KSU_SUSFS
	struct selinux_audit_data sad;
#endif
```
 
**Step 2** — Insert the following block at the appropriate location:
 
```c
if (unlikely(sad.tsid == susfs_ksu_sid && READ_ONCE(susfs_is_avc_log_spoofing_enabled))) {
	if (rc)
		audit_log_format(ab, " tsid=%d", susfs_priv_app_sid);
	else
		audit_log_format(ab, " tcontext=%s", "u:r:priv_app:s0:c512,c768");
	goto bypass_orig_flow;
}
```
 
---
 
#### Form 3: `(sad->state, sad->tsid, &scontext, &scontext_len)`
 
**Common in**: Kernel 5.4 and newer
 
This is the complete `state` definition. Apply the upstream change directly:
 
```c
if (unlikely(sad->tsid == susfs_ksu_sid && READ_ONCE(susfs_is_avc_log_spoofing_enabled))) {
	if (rc)
		audit_log_format(ab, " tsid=%d", susfs_priv_app_sid);
	else
		audit_log_format(ab, " tcontext=%s", "u:r:priv_app:s0:c512,c768");
	goto bypass_orig_flow;
}
```