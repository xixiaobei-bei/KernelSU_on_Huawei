# KernelSU for Huawei

- KernelSU kernels for Huawei devices!

- Currently supports KernelSU,RKSU,KernelSU-Next,SukiSU-Nova and BakaSU.

- Thanks to all contributors — I'm standing on the shoulders of giants.

> [!CAUTION]
>
> Rooting your device may void its warranty and could cause permanent damage if not done correctly. Please ensure you create a full backup before proceeding, read the documentation to confirm compatibility with your device, follow all reference guides, and have a recovery plan ready. The author of this project (xixiaobei) and any other individuals assume no responsibility for any consequences resulting from improper operation!
>

## Download

### Download via GitHub Releases

You can download it from [this page](https://github.com/xixiaobei-bei/KernelSU_on_Huawei/releases).Select the latest Release, find the corresponding file, and click to download.

### Download Development Versions via GitHub Actions

> [!WARNING]
>
> The development version has not been confirmed to be fully usable and may contain unknown issues!
>

> [!NOTE]
>
> Downloading via GitHub Actions requires logging into your GitHub account for the download button to appear.
>

Open the [GitHub Actions page for this project](https://github.com/xixiaobei-bei/KernelSU_on_Huawei/actions),select the "Build Kernel Release" section from the left Action list, choose the latest compilation task, and then download the file corresponding to your device.

## Naming Convention

`device-code_base-firmware_KernelSU-type(_DroidSpace)(_SuSFS_KPM)_SELinux-state`

Example:

`MHA_EMUI9.0_BakaSU_DroidSpace_SuSFS_KPM_PM.img`

This indicates a BakaSU with DroidSpace kernel with SuSFS and KPM support for the MHA model running EMUI 9.0, with SELinux in permissive mode.

## Important Notes

- If you flash a PM kernel, you must decrypt the DATA partition before the device can boot.

- Always flash a kernel that matches the device's base firmware; flashing a mismatched kernel may prevent the device from booting!

- Official KernelSU dropped non-GKI kernels in v1.0. If your device requires a non-GKI kernel, use the [v0.9.2 manager](https://github.com/tiann/KernelSU/releases/download/v0.9.2/KernelSU_v0.9.2_11682-release.apk). Other KernelSU branches are unaffected.

## Flashing (Installation)

1. Unlock the bootloader.
2. Download the corresponding kernel for your device and firmware.
3. Boot the phone into fastboot mode and connect it to your computer.
4. In the fastboot/ADB tools directory on your computer, run:

```bash
fastboot flash kernel <kernel-file>
```

If you are flashing a PM kernel, decrypt and (if necessary) reformat the DATA partition before booting.

## Install the manager.

After the device reboots, install the corresponding manager to obtain Root access. The manager corresponding to each KernelSU branch is listed in the table below:
|KernelSU branches name|Manager version|Download links|
|:---:|:---:|:---:|
|KernelSU|v0.9.2|[GithubRelease](https://github.com/tiann/KernelSU/releases/download/v0.9.2/KernelSU_v0.9.2_11682-release.apk)|
|RKSU|v3.0.0-30-legacy|[GithubReleases](https://github.com/rsuntk/KernelSU/releases/download/v3.0.0-30-legacy/KernelSU_v3.0.0-30-legacy_32334-release.apk)
|KernelSU-Next|Lastest|[GithubReleases](https://github.com/KernelSU-Next/KernelSU-Next/releases)|
|SukiSU-Nova|Lastest|[GithubReleases](https://github.com/SukiSU-Nova/SukiSU-Nova/releases/)|
|BakaSU|Lastest|[GithubActions](https://github.com/Baka-SU/BakaSU/actions/workflows/build-manager.yml)

> [!NOTE]
>
> Downloading via GitHub Actions requires logging into your GitHub account for the download button to appear.
>

# Supported Devices

|Model Name|Model Code|Supported Systems|Support Status|More Links|
|:---:|:---:|:---:|:---:|:---:|
|Mate9 Series|MHA|HarmonyOS 2.0, EMUI 9.0|KernelSU, RKSU, KernelSU-Next, KernelSU-Next+DroidSpace(HarmonyOS2.0), SukiSU-Nova, BakaSU|None|
|Mate10 Series|ALP|EMUI 9.1, EMUI 9.0|RKSU,SukiSU-Nova(EMUI9.1)|None|
|Mate10 Pro Series|BLA|EMUI 9.1, HarmonyOS 2.0(SukiSU-Nova)|KernelSU, SukiSU-Nova(HarmonyOS 2.0)|[android_kernel_huawei_blanc](https://github.com/Coconutat/android_kernel_huawei_blanc)|
|Mate20 Series|HMA|EMUI 9.1|SukiSU-Nova|None|
|Mate20 Pro Series|LYA|EMUI 9.0|RKSU|None|
|Mate RS PORSCHE DESIGN|NEO|EMUI 9.0|RKSU|None|
|P10 Series|VTR|EMUI 9.0, EMUI 9.1, HarmonyOS 2.0|KernelSU|[android_kernel_huawei_hi3660_HM2](https://github.com/Coconutat/android_kernel_huawei_hi3660_HM2)|
|P10 Plus Series|VKY|EMUI 9.0, HarmonyOS 2.0|RKSU|None|
|P20 Series|EML|EMUI 9.1|KernelSU|[KernelSU_on_Huawei_P20](https://github.com/Z841973620/KernelSU_on_Huawei_P20/tree/KernelSU_on_Huawei/kernel)|
|P20 Pro Series|CLT|EMUI 9.1|KernelSU|None|
|P30 Series|ELE|EMUI 9.1, HarmonyOS 2.0|RKSU|None|
|P40 Series|ELS|EMUI10.1|RKSU|None|
|Honor 7X Series|BND|EMUI 9.1|RKSU|None|
|Honor V9 Series|DUK|HarmonyOS 2.0|KernelSU|None|
|Honor V20 Series|PCT|EMUI9.1|SukiSU-Nova|None|
|Honor 9 Series|STF|EMUI 9.0|KernelSU|None|
|Honor 9X Series|HLK|EMUI 10.1|RKSU|None|
|Honor 10 Lite Series|HRY|EMUI 9.1|RKSU|None|
|Honor Play Series|COR|EMUI 9.1|RKSU|None|
|Honor Pad 5 Series|AGS2|EMUI 9.1|RKSU|None|
|Nova 2s Series|HWI|HarmonyOS 2.0|RKSU|None|
|Nova 3 Series|PAR|HarmonyOS 2.0|RKSU|None|
|Nova 3i Series|INE|EMUI 9.1|RKSU, BakaSU|[BakaSU Source Code](https://github.com/yorgirisr/android_kernel_huawei_kirin710_BakaSU-Legacy-ReSukiSU)|
|Nova 4 Series|VCE|EMUI 9.0, HarmonyOS 3.0|KernelSU, SukiSU-Nova, RKSU|None|
|Nova 4e Series|MAR|EMUI 10.0|RKSU|None|
|Nova 5i Series|GLK|EMUI 9.1|RKSU|None|
|Nova 5i Pro Series|SPN|EMUI 9.1|SukiSU-Nova|None|
|Nova 5 Series|SEA-AL00, SEA-TL00|EMUI 9.1|RKSU|None|
|Nova 5 Pro Series|SEA-AL10, SEA-TL10, SEA-TL10HKA|EMUI 9.1, HarmonyOS 4.0(SukiSU-Nova)|BakaSU, SukiSU-Nova(HarmonyOS 4.0)|None|
|Nova 7 SE Series|CDY|HarmonyOS 2.0, HarmonyOS 3.0|RKSU|None|
|Enjoy 8 Series|LDN|EMUI8.0|BakaSU|[kernel_huawei_enjoy8_msm8937](https://github.com/QiTianCatKiss/kernel_huawei_enjoy8_msm8937)|
|Enjoy 9 Plus Series|JKM|EMUI 9.1, HarmonyOS 2.0|KernelSU|None|
|Enjoy 9s Series|POT|EMUI 9.0|RKSU|None|
|Enjoy 10 Plus Series|STK|EMUI 9.1|RKSU|None|
|Enjoy 8 Plus Series|FLA|EMUI 9.1|RKSU|None|
|Huawei MediaPad M3 Lite Series|CPN|LineageOS 17.1|KernelSU-Next|[Source kernel](https://github.com/Huawei-Dev/android_kernel_huawei_bach), [Required base package](https://www.coolapk.com/feed/62006426?s=MTU5NjM4YzUxYmZkYjY0ZzZhMTZkYjM2ega1621)|
|Huawei MediaPad M5 Series|SHT|EMUI 9.1|RKSU|None|

### More devices coming...

## Roadmap / Future Plans

- [x] Add an official website
- [x] Add GitHub Actions for automatic builds
- [x] Add support for SukiSU-Ultra
- [x] Add automatic ManualHooks integration
- [x] Add support for RKSU
- [x] Add support for ReSukiSU
- [x] Add support for SUSFS
- [x] Add support for KPM(Only Support Based EMUI 9 OS Devices's Kernel)
- [x] Add support for ReSukiSU's multi-manager.
- [x] Add DroidSpace support.

# Contributing

If you'd like to contribute, there are two main ways:

## Method 1

Follow the tutorial on the [offical webside](https://xixiaobei-bei.github.io/KernelSU_on_Huawei/guide/how-to-build.html) to build your kernel, package it, and send it to my email:

jiaxi120516@outlook.com

If you have a GitHub account, include your username and I'll add you as a project contributor.

## Method 2

Send your device model, Android version, system version, and kernel version (kernel must be at least 4.9) to:

jiaxi120516@outlook.com

I'll try to build and test it on the weekend.

# Changes (What was modified)

KernelSU-related:
- `fs/open.c` — `faccessat`
- `fs/exec.c` — `do_execveat_common`
- `fs/read_write.c` — `vfs_read`
- `stat.c` — `vfs_fstatat`

ManualHooks related:
- `fs/open.c` — `faccessat`
- `fs/exec.c` — `do_execve`
- `fs/read_write.c` — `SYSCALL_DEFINE3`
- `stat.c` — `vfs_fstatat`
- `kernel/reboot.c` — `SYSCALL_DEFINE4`
- `kernel/sys.c` — `setuid`
- `security/selinux/hooks.c` — `check_nnp_nosuid`

KernelSU Safe Mode-related:
- `drivers/input/input.c` — `input_handle_event`

KernelSU modules:

- `security/selinux/hooks.c` — see [this commit](https://github.com/sticpaper/android_kernel_xiaomi_msm8998-ksu/commit/09a4672c0f521bf6b05daf24b207b125830a6fc5)

- `fs/namespace.c` — `path_umount` method

## Special Thanks (in no particular order)

- [tiann](https://github.com/tiann) / [KernelSU](https://github.com/tiann/KernelSU/) — KernelSU author

- [rsuntk](https://github.com/rsuntk) / [KernelSU](https://github.com/rsuntk/KernelSU)——added support for KernelSU on kernels below the 5.x version

- [KernelSU-Next](https://github.com/KernelSU-Next/) / [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) — KernelSU-Next authors

- [SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) — SukiSU-Nova author

- [BakaSU](https://github.com/Baka-SU/BakaSU) — added support for SukiSU-Nova on kernels below the 5.x version

- [Coconutat](https://github.com/Coconutat)—Participate in partial project maintenance work

- [dabao1955](https://github.com/dabao1955) / [KernelSU_General_porting_guide](https://github.com/dabao1955/KernelSU_General_porting_guide) — basic guide for building KernelSU kernels

- [xfy2412](https://github.com/xfy2412)——Added KernelSU and SukiSU-Nova support for Huawei Nova4

- [xqlpx](https://github.com/xqlpx)——Added RKSU support for Huawei Nova Y 10Plus

- [Phoenix](https://github.com/mah1618)——Added KernelSU-Next support for Huawei PadM3 Lite.

- [841973620](https://github.com/Z841973620)——Added KernelSU support for Huawei P20.

- [zknsmsw](https://github.com/zknsmsw)——Added RKSU support for Huawei Mate 20 Pro.

- [misaka1145](https://github.com/zfgysyuef)——Added SuSFS v2.2.0 support and fixed the problem of getting root.

- [QiTianCatKiss](https://github.com/QiTianCatKiss) / [kernel_huawei_enjoy8_msm8937](https://github.com/QiTianCatKiss/kernel_huawei_enjoy8_msm8937)——Added BakaSU support for Huawei Enjoy 8.

- [yorgirisr](https://github.com/yorgirisr) / [android_kernel_huawei_kirin710_BakaSU-Legacy-ReSukiSU](https://github.com/yorgirisr/android_kernel_huawei_kirin710_BakaSU-Legacy-ReSukiSU)——Added BakaSU support for Huawei Nova3i.
