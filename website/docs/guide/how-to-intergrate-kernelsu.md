# 如何集成不带SuSFS的KernelSU？

## 获取源码

[华为&老荣耀的官方源码](https://consumer.huawei.com/en/opensource/)

[新荣耀的官方源码](https://www.honor.com/global/opensource/)

在其中输入设备型号代码，下载后打开`Code_Opensource\kernel`文件夹，这为你的内核源码，解压出来即可

:::warning

由于编码原因，只能在Linux环境下解压到非ntfs/fat分区，否则会无法编译

:::

### 其他设备可寻找第三方ROM的内核源码或在互联网搜索

## 更改内核

:::tip

defconfig配置文件在 内核源码目录/arch/arm64/configs 文件夹下的defconfig结尾的文件，可能有多个，根据你的手机型号来

:::
### 需要关闭defconfig配置文件的以下选项：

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
CONFIG_HUAWEI_PROC_CHECK_ROOT=y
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

这些内容需要改成如下格式：

```text
# CONFIG_XXXXXX is not set
```

自动替换命令：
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

将最后的`merge_hi3660_defconfig`替换为你的配置文件

### 可选部分： 

:::details 宽容SELinux

```text
# CONFIG_SECURITY_SELINUX_DEVELOP is not set
```

改为

```
CONFIG_SECURITY_SELINUX_DEVELOP=y
```

:::

:::details 关闭AVB验证：

```text
CONFIG_DM_VERITY=y  
CONFIG_DM_VERITY_AVB=y
```

改为

```text
# CONFIG_DM_VERITY is not set  
# CONFIG_DM_VERITY_AVB is not set 
```

:::

### 修改hook.c以修复无法获取root

:::tip
RKSU集成时已包含本补丁。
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

## 集成KernelSU

### 1.拉取源码

```shell
curl -LSs "https://raw.githubusercontent.com/tiann/KernelSU/main/kernel/setup.sh" | bash -s v0.9.2
```

:::tip

KernelSU官方的v0.9.5的源码与内核代码冲突，拉取源码要用v0.9.2版本

:::

### 2.启用KernelSU

在你的设备defconfig配置文件最后加入以下几行：

```text
# KernelSU
CONFIG_KSU=y
```

若要开启KernelSU的调试模式，还需要加入：

```text
CONFIG_KSU_DEBUG=y
```

### 3.应用补丁

参考[KernelSU官网](https://kernelsu.org/zh_CN/guide/how-to-integrate-for-non-gki.html##modify-kernel-source-code)修改

:::warning

注意，若你的内核没有vfs_statx和do_faccessat，不要抄写上面的通用代码，要用下面给的，不要忽略！

:::

## 集成KernelSU-Next

### 1.拉取源码

```shell
curl -LSs "https://raw.githubusercontent.com/KernelSU-Next/KernelSU-Next/next/kernel/setup.sh" | bash -s legacy
```

### 2.启用KernelSU

在你的设备defconfig配置文件最后加入以下几行：

```text
# KernelSU-Next
CONFIG_KSU=y
```

若要开启KernelSU-Next的调试模式，还需要加入：

```text
CONFIG_KSU_DEBUG=y
```

### 3.应用补丁

参考[KernelSU-Next官网](https://kernelsu-next.github.io/webpage/pages/how-to-integrate-for-non-gki.html#manually-modify-the-kernel-source)修改

## 集成RKSU

### 1.拉取源码

```shell
curl -LSs "https://raw.githubusercontent.com/rsuntk/KernelSU/main/kernel/setup.sh" | bash -s v3.0.0-30-legacy
```

### 2.启用RKSU

在你的设备defconfig配置文件最后加入以下几行：

```text
# KernelSU
CONFIG_KSU=y
CONFIG_KSU_MANUAL_HOOK=y
```

若要开启RKSU的调试模式，还需要加入：

```text
CONFIG_KSU_DEBUG=y
```

### 3.应用补丁

[4.4-4.9版本内核](https://github.com/rksuorg/kernel_patches/blob/master/manual_hook/kernel-4.4_4.9.patch)

[4.14内核](https://github.com/rksuorg/kernel_patches/blob/master/manual_hook/kernel-4.14.patch)

此外，你还可以通过[KernelSU官网](https://kernelsu.org/guide/how-to-integrate-for-non-gki.html#manually-modify-the-kernel-source)回溯`path_umount`以获得卸载模块功能

## 集成SukiSU-Nova

### 1.拉取源码

```shell
curl -LSs "https://git.nya.shirkneko.top:20003/shirkneko/SukiSU/raw/branch/main/kernel/setup.sh" | bash -s builtin-new
```

### 2.启用SukiSU-Nova

在你的设备defconfig配置文件最后加入以下几行：

```text
# SukiSU-Nova
CONFIG_KSU=y
CONFIG_KSU_TAMPER_SYSCALL_TABLE=y
```

若要开启SukiSU-Nova的调试模式，还需要加入：

```text
CONFIG_KSU_DEBUG=y
```

## 集成BakaSU

### 1.拉取源码

```shell
curl -LSs "https://raw.githubusercontent.com/Baka-SU/BakaSU/main/kernel/setup.sh" | bash
```

### 2.启用BakaSU

在你的设备defconfig配置文件最后加入以下几行：

```text
# BakaSU
CONFIG_KSU=y
CONFIG_KSU_MANUAL_HOOK=y
```

若要开启BakaSU的调试模式，还需要加入：

```text
CONFIG_KSU_DEBUG=y
```

### 3.应用补丁

参考[BakaSU官网](https://bakasu.org/guide/manual-integrate)修改