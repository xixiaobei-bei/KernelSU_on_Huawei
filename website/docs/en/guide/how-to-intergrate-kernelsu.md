# How to intergrate kernelsu without SuSFS?

## Obtaining the Source Code

[Huawei and Old HONOR's Official Source Code](https://consumer.huawei.com/en/opensource/)

[New HONOR's Official Source Code](https://www.honor.com/global/opensource/)

Enter your device model code, download, and open the ```Code_Opensource\kernel``` folder. This is your kernel source code; extract it.

:::warning

Due to encoding limitations, it can only be extracted to a non-NTFS/FAT partition in a Linux environment; otherwise, compilation will fail.

:::

### For other devices, you can find the kernel source code of third-party ROMs or search on the internet.

## Modifying the Kernel

:::tip

The defconfig configuration file is located in the kernel source directory /arch/arm64/configs folder, and there may be multiple files ending in defconfig, depending on your phone model.

:::
### The following options of the defconfig configuration file need to be turned off:

```text
CONFIG_HISI_PMALLOC=y
CONFIG_HIVIEW_SELINUX=y
CONFIG_HISI_SELINUX_EBITMAP_RO=y
CONFIG_HISI_SELINUX_PROT=y
CONFIG_HISI_RO_LSM_HOOKS=y
CONFIG_INTEGRITY=y
CONFIG_INTEGRITY_AUDIT=y
CONFIG_HUAWEI_CRYPTO_TEST_MDPP=y
CONFIG_HUAWEI_SELINUX_DSM=y
CONFIG_HUAWEI_HIDESYMS=y
CONFIG_HW_SLUB_SANITIZE=y
CONFIG_HUAWEI_ PROC_CHECK_ROOT=y
CONFIG_HW_ROOT_SCAN=y
CONFIG_HUAWEI_EIMA=y
CONFIG_HUAWEI_EIMA_ACCESS_CONTROL=y
CONFIG_HW_DOUBLE_FREE_DYNAMIC_CHECK=y
CONFIG_HKIP_ATKINFO=y
CONFIG_HW_KERNEL_STP=y
CONFIG_HISI_HHEE=y
CONFIG_HISI_HHEE_TOKEN=y
CONFIG_HISI_DIEID=y
CONFIG_HISI_SUBPMU=y
CONFIG_TEE_ANTIROOT_CLIENT=y
CONFIG_HWAA=y
```

These contents need to be changed to the following format:

```text
# CONFIG_XXXXXX is not set
```

Automatic replacement command:

```shell
sed -i '/^CONFIG_HISI_PMALLOC=y$/c\# CONFIG_HISI_PMALLOC is not set
/^CONFIG_HIVIEW_SELINUX=y$/c\# CONFIG_HIVIEW_SELINUX is not set
/^CONFIG_HISI_SELINUX_EBITMAP_RO=y$/c\# CONFIG_HISI_SELINUX_EBITMAP_RO is not set
/^CONFIG_HISI_SELINUX_PROT=y$/c\# CONFIG_HISI_SELINUX_PROT is not set
/^CONFIG_HISI_RO_LSM_HOOKS=y$/c\# CONFIG_HISI_RO_LSM_HOOKS is not set
/^CONFIG_INTEGRITY=y$/c\# CONFIG_INTEGRITY is not set
/^CONFIG_INTEGRITY_AUDIT=y$/c\# CONFIG_INTEGRITY_AUDIT is not set
/^CONFIG_HUAWEI_CRYPTO_TEST_MDPP=y$/c\# CONFIG_HUAWEI_CRYPTO_TEST_MDPP is not set
/^CONFIG_HUAWEI_SELINUX_DSM=y$/c\# CONFIG_HUAWEI_SELINUX_DSM is not set
/^CONFIG_HUAWEI_HIDESYMS=y$/c\# CONFIG_HUAWEI_HIDESYMS is not set
/^CONFIG_HW_SLUB_SANITIZE=y$/c\# CONFIG_HW_SLUB_SANITIZE is not set
/^CONFIG_HUAWEI_PROC_CHECK_ROOT=y$/c\# CONFIG_HUAWEI_PROC_CHECK_ROOT is not set
/^CONFIG_HW_ROOT_SCAN=y$/c\# CONFIG_HW_ROOT_SCAN is not set
/^CONFIG_HUAWEI_EIMA=y$/c\# CONFIG_HUAWEI_EIMA is not set
/^CONFIG_HUAWEI_EIMA_ACCESS_CONTROL=y$/c\# CONFIG_HUAWEI_EIMA_ACCESS_CONTROL is not set
/^CONFIG_HW_DOUBLE_FREE_DYNAMIC_CHECK=y$/c\# CONFIG_HW_DOUBLE_FREE_DYNAMIC_CHECK is not set
/^CONFIG_HKIP_ATKINFO=y$/c\# CONFIG_HKIP_ATKINFO is not set
/^CONFIG_HW_KERNEL_STP=y$/c\# CONFIG_HW_KERNEL_STP is not set
/^CONFIG_HISI_HHEE=y$/c\# CONFIG_HISI_HHEE is not set
/^CONFIG_HISI_HHEE_TOKEN=y$/c\# CONFIG_HISI_HHEE_TOKEN is not set
/^CONFIG_HISI_DIEID=y$/c\# CONFIG_HISI_DIEID is not set
/^CONFIG_HISI_SUBPMU=y$/c\# CONFIG_HISI_SUBPMU is not set
/^CONFIG_TEE_ANTIROOT_CLIENT=y$/c\# CONFIG_TEE_ANTIROOT_CLIENT is not set

/^CONFIG_HWAA=y$/c\# CONFIG_HWAA is not set' merge_hi3660_defconfig
```

Replace the last `merge_hi3660_defconfig` with your configuration file

### Optional Part:

:::details Permissive SELinux

```text
# CONFIG_SECURITY_SELINUX_DEVELOP is not set
```

Change to

```text
CONFIG_SECURITY_SELINUX_DEVELOP=y
```

:::

:::details Disable AVB Verification

```text
CONFIG_DM_VERITY=y
CONFIG_DM_VERITY_AVB=y

```

Change to

```text
# CONFIG_DM_VERITY is not set
# CONFIG_DM_VERITY_AVB is not set
```

:::

### Modify hook.c to fix the problem "Can't get root"

:::tip
This patch is already included when RKSU is integrated.
:::

```diff
diff -uNr a/security/selinux/hooks.c b/security/selinux/hooks.c
--- a/security/selinux/hooks.c	2019-02-27 18:31:35.000000000 +0800
+++ b/security/selinux/hooks.c	2026-08-28 13:30:21.276759515 +0800
@@ -2291,16 +2291,37 @@
 			    const struct task_security_struct *old_tsec,
 			    const struct task_security_struct *new_tsec)
 {
+#ifdef CONFIG_KSU
+    static u32 ksu_sid;
+    char *secdata;
+#endif
 	int nnp = (bprm->unsafe & LSM_UNSAFE_NO_NEW_PRIVS);
 	int nosuid = !mnt_may_suid(bprm->file->f_path.mnt);
 	int rc;
 
+#ifdef CONFIG_KSU
+    int error;
+    u32 seclen;
+#endif
 	if (!nnp && !nosuid)
 		return 0; /* neither NNP nor nosuid */
 
 	if (new_tsec->sid == old_tsec->sid)
 		return 0; /* No change in credentials */
 
+#ifdef CONFIG_KSU
+    if (!ksu_sid)
+        security_secctx_to_secid("u:r:su:s0", strlen("u:r:su:s0"), &ksu_sid);
+
+    error = security_secid_to_secctx(old_tsec->sid, &secdata, &seclen);
+    if (!error) {
+        rc = strcmp("u:r:init:s0", secdata);
+        security_release_secctx(secdata, seclen);
+        if (rc == 0 && new_tsec->sid == ksu_sid)
+            return 0;
+    }
+#endif
+
 	/*
 	 * The only transitions we permit under NNP or nosuid
 	 * are transitions to bounded SIDs, i.e. SIDs that are
```

## Integrating KernelSU

### 1. Pull Source Code

```shell
curl -LSs "https://raw.githubusercontent.com/tiann/KernelSU/main/kernel/setup.sh" | bash -s v0.9.2
```

:::tip

The official KernelSU v0.9.5 source code conflicts with the kernel code; you need to use version v0.9.2 to pull the source code.

:::

### 2. Enable KernelSU

Add the following lines to the end of your device's defconfig configuration file:

```text
# KernelSU
CONFIG_KSU=y
```

To enable KernelSU's debug mode, you also need to add:

```text
CONFIG_KSU_DEBUG=y
```

### 3. Apply the Patch

Refer to the [KernelSU official website](https://kernelsu.org/zh_CN/guide/how-to-integrate-for-non-gki.html##modify-kernel-source-code) for modification.

:::warning

If your kernel does not have vfs_statx and do_faccessat, do not copy the general code above; use the code provided below. Do not ignore it!

:::

## Integrating KernelSU-Next

### 1. Pull Source Code

```shell
curl -LSs "https://raw.githubusercontent.com/KernelSU-Next/KernelSU-Next/next/kernel/setup.sh" | bash -s legacy
```

### 2. Enable KernelSU

Add the following lines to the end of your device's defconfig configuration file:

```text
# KernelSU-Next
CONFIG_KSU=y
```

To enable KernelSU-Next's debug mode, you also need to add:

```text
CONFIG_KSU_DEBUG=y
```

### 3. Apply the Patch

Refer to the [KernelSU-Next official website](https://kernelsu-next.github.io/webpage/pages/how-to-integrate-for-non-gki.html#manually-modify-the-kernel-source) for modification.

## Integrating RKSU

### 1. Pull the source code

```shell
curl -LSs "https://raw.githubusercontent.com/rsuntk/KernelSU/main/kernel/setup.sh" | bash -s v3.0.0-30-legacy
```

### 2.Enable RKSU

Add the following lines to the end of your device's defconfig file:

```text
# KernelSU
CONFIG_KSU=y
CONFIG_KSU_MANUAL_HOOK=y
```

To enable RKSU's debug mode, you also need to add:

```text
CONFIG_KSU_DEBUG=y
```

### 3.Apply patches

[4.4-4.9 kernel version](https://github.com/rksuorg/kernel_patches/blob/master/manual_hook/kernel-4.4_4.9.patch)

[4.14 kernel version](https://github.com/rksuorg/kernel_patches/blob/master/manual_hook/kernel-4.14.patch)

In addition, you can also backport path_umount via the [KernelSU offical webside](https://kernelsu.org/guide/how-to-integrate-for-non-gki.html#manually-modify-the-kernel-source) to enable the module unmount feature.

## Integrate SukiSU-Nova

### 1.Pull the Source Code

```shell
curl -LSs "https://git.nya.shirkneko.top:20003/shirkneko/SukiSU/raw/branch/main/kernel/setup.sh" | bash -s builtin-new
```

### 2.Enable SukiSU-Nova

Add the following lines to the end of your device's defconfig file:

```text
# SukiSU-Nova
CONFIG_KSU=y
CONFIG_KSU_TAMPER_SYSCALL_TABLE=y
```

To enable SukiSU-Nova's debug mode, you also need to add:

```text
CONFIG_KSU_DEBUG=y
```

## Integrate BakaSU

### 1.Pull the Sources Code

```shell
curl -LSs "https://raw.githubusercontent.com/Baka-SU/BakaSU/main/kernel/setup.sh" | bash
```

### 2.Enable BakaSU

Add the following lines to the end of your device's defconfig file:

```text
# BakaSU
CONFIG_KSU=y
CONFIG_KSU_MANUAL_HOOK=y
```

To enable BakaSU's debug mode, you also need to add:

```text
CONFIG_KSU_DEBUG=y
```

### 3.Apply Patches

Refer to the [BakaSU offical webside](https://bakasu.org/guide/manual-integrate) to modify.