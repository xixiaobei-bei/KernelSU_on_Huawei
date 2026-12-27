# KernelSU on Huawei

[[简体中文](README.md)]  [[English](README_en.md)]

- 适用于华为的KernelSU内核！

- 现支持KernelSU、RKSU、KernelSU-Next、SukiSU-Nova和BakaSU

- 感谢各位贡献作者，我只是站在了巨人的肩膀上

> [!CAUTION]
>
> Root 您的设备可能会使保修失效，如果操作不当可能会造成永久性损坏。 请务必在继续之前创建完整备份，阅读文档确保与您的设备兼容，遵循文档参考，准备好恢复计划。由操作不当导致的任何后果不由本项目作者(xixiaobei)及任何人负责！
>

## 下载

### 通过GithubReleases下载

可以在[此页面](https://github.com/xixiaobei-bei/KernelSU_on_Huawei/releases)下载，选择最新Release找到对应文件点击下载即可

### 通过GithubAction下载开发版

> [!WARNING]
>
> 开发版没有被确定完全可用，可能包含未知的问题！
>

> [!NOTE]
>
> 通过GithubAction下载需要登陆Github账号才可以显示下载按钮
>

打开[本项目GithubAction页面](https://github.com/xixiaobei-bei/KernelSU_on_Huawei/actions)，选择左侧Action列表的Build Kernel Release板块，选择最新编译任务，然后找到设备对应的文件下载

## 命名规则

`机型代码_底包版本_KernelSU类型(_DroidSpace)(_SuSFS_KPM)_SELinux状态`

例如：

`MHA_EMUI9.0_BakaSU_DroidSpace_SuSFS_KPM_PM.img`

代表支持MHA型号EMUI9.0底包设备支持带SuSFS、KPM和DroidSpace的BakaSU内核且SELinux状态为宽容

## 注意事项

- 若选择PM内核刷入，则需要先解密DATA分区才可开机

- 请选择对应底包的内核再刷入，否则会无法开机！

- KernelSU官方在1.0版本已经舍弃非GKI内核，所以需要使用 [v0.9.2的管理器](https://github.com/tiann/KernelSU/releases/download/v0.9.2/KernelSU_v0.9.2_11682-release.apk) ，其他KernelSU分支不受影响

## 刷入

1.解锁Bootloader

2.下载对应内核

3.手机进入fastboot模式，连接电脑

4.电脑上在ADB工具目录下输入以下命令

```bash
fastboot flash kernel <内核文件>
```

若是PM内核，请解密DATA后格式化DATA分区才可开机

## 安装管理器

设备重启后安装对应管理器即可获取Root权限，对应KernelSU分支对应的管理器见下表：
|KernelSU分支|对应管理器版本|下载链接|
|:---:|:---:|:---:|
|KernelSU|v0.9.2|[GithubRelease](https://github.com/tiann/KernelSU/releases/download/v0.9.2/KernelSU_v0.9.2_11682-release.apk)|
|RKSU|v3.0.0-30-legacy|[GithubReleases](https://github.com/rsuntk/KernelSU/releases/download/v3.0.0-30-legacy/KernelSU_v3.0.0-30-legacy_32334-release.apk)
|KernelSU-Next|最新版|[GithubReleases](https://github.com/KernelSU-Next/KernelSU-Next/releases)|
|SukiSU-Nova|最新版|[GithubReleases](https://github.com/SukiSU-Nova/SukiSU-Nova/releases)|
|BakaSU|最新版|[GithubActions](https://github.com/Baka-SU/BakaSU/actions/workflows/build-manager.yml)

> [!NOTE]
>
> 通过GithubAction下载需要登陆Github账号才可以显示下载按钮
>

# 支持设备
|机型名称|机型代码|支持系统|支持情况|更多链接|
|:---:|:---:|:---:|:---:|:---:|
|Mate9 系列|MHA|HarmonyOS2.0、EMUI9.0|KernelSU、RKSU、KernelSU-Next、KernelSU-Next+DroidSpace(HarmonyOS2.0)、SukiSU-Nova、BakaSU|无|
|Mate10 系列|ALP|EMUI9.1、EMUI9.0|RKSU、SukiSU-Nova(EMUI9.1)|无|
|Mate10 Pro 系列|BLA|EMUI9.1、HarmonyOS2.0(SukiSU-Nova)|KernelSU、SukiSU-Nova(HarmonyOS2.0)|[android_kernel_huawei_blanc](https://github.com/Coconutat/android_kernel_huawei_blanc)|
|Mate20 系列|HMA|EMUI9.1|SukiSU-Nova|无|
|Mate20 Pro 系列|LYA|EMUI9.0|RKSU|无|
|MateRS 保时捷设计|NEO|EMUI9.0|RKSU|无|
|P10 系列|VTR|EMUI9.0、EMUI9.1、HarmonyOS2.0|KernelSU|[android_kernel_huawei_hi3660_HM2](https://github.com/Coconutat/android_kernel_huawei_hi3660_HM2)|
|P10 Plus 系列|VKY|EMUI9.0、HarmonyOS2.0|RKSU|无|
|P20 系列|EML|EMUI9.1|KernelSU|[KernelSU_on_Huawei_P20](https://github.com/Z841973620/KernelSU_on_Huawei_P20/tree/KernelSU_on_Huawei/kernel)|
|P20 Pro 系列|CLT|EMUI9.1|KernelSU|无|
|P30 系列|ELE|EMUI9.1、HarmonyOS2.0|RKSU|无|
|P40 系列|ELS|EMUI10.1|RKSU|无|
|荣耀7X 系列|BND|EMUI9.1|RKSU|无|
|荣耀V9 系列|DUK|HarmonyOS2.0|KernelSU|无|
|荣耀V20 系列|PCT|EMUI9.1|SukiSU-Nova|无|
|荣耀9 系列|STF|EMUI9.0|KernelSU|无|
|荣耀9X 系列|HLK|EMUI10.1|RKSU|无|
|荣耀10 Lite 系列|HRY|EMUI9.1|RKSU|无|
|荣耀Play 系列|COR|EMUI9.1|RKSU|无|
|荣耀平板5 系列|AGS2|EMUI9.1|RKSU|无|
|Nova 2s 系列|HWI|HarmonyOS2.0|RKSU|无|
|Nova 3 系列|PAR|HarmonyOS2.0|RKSU|无|
|Nova 3i 系列|INE|EMUI9.1|RKSU、BakaSU|[BakaSU内核源码](https://github.com/yorgirisr/android_kernel_huawei_kirin710_BakaSU-Legacy-ReSukiSU)|
|Nova4 系列|VCE|EMUI9.0、HarmonyOS3.0|KernelSU、SukiSU-Nova、RKSU|无|
|Nova4e 系列|MAR|EMUI10.0|RKSU|无|
|Nova 5i 系列|GLK|EMUI9.1|RKSU|无|
|Nova 5i Pro 系列|SPN|EMUI9.1|SukiSU-Nova|无|
|Nova 5 系列|SEA-AL00、SEA-TL00|EMUI9.1|RKSU|无|
|Nova 5 Pro 系列|SEA-AL10、SEA-TL10、SEA-TL10HKA|EMUI9.1、HarmonyOS4.0(SukiSU-Nova)|BakaSU、SukiSU-Nova(HarmonyOS4.0)|无|
|Nova 7 SE 系列|CDY|HarmonyOS2.0、HarmonyOS3.0|RKSU|无|
|畅享8 系列|LDN|EMUI8.0|BakaSU|[kernel_huawei_enjoy8_msm8937](https://github.com/QiTianCatKiss/kernel_huawei_enjoy8_msm8937)|
|畅享9 Plus 系列|JKM|EMUI9.1、HarmonyOS2.0|KernelSU|无|
|畅享9s 系列|POT|EMUI9.0|RKSU|无|
|畅享10 Plus 系列|STK|EMUI9.1|RKSU|无|
|畅享8 Plus 系列|FLA|EMUI9.1|RKSU|无|
|华为平板M3青春版 系列|CPN|LineageOS17.1|KernelSU-Next|[源内核](https://github.com/Huawei-Dev/android_kernel_huawei_bach)、[所需底包](https://www.coolapk.com/feed/62006426?s=MTU5NjM4YzUxYmZkYjY0ZzZhMTZkYjM2ega1621)|
|华为平板M5 系列|SHT|EMUI9.1|RKSU|无|

### 持续更新中...

## 未来计划

- [x] 添加官方网站
- [x] 添加GithubAction自动编译功能
- [x] 添加对SukiSU-Ultra的支持
- [x] 添加ManualHooks自动集成的支持
- [x] 添加对RKSU的支持
- [x] 添加对ReSukiSU的支持
- [x] 添加对SUSFS的支持
- [x] 添加对KPM的支持(仅兼容基于EMUI9设备的内核)
- [x] 添加对ReSukiSU的多管理器支持
- [x] 增加对DroidSpace的支持
  
# 贡献项目

## 方法1

按照[官网](https://xixiaobei-bei.github.io/KernelSU_on_Huawei/guide/how-to-build.html)的教程编译出自己的内核后打包发给我的邮箱

jiaxi120516@outlook.com

有Github账号的可以把名字一并发给我，我会把你加入项目贡献者

## 方法2

将自己的 设备型号，安卓版本，系统版本和内核版本(内核至少得是4.9版本) 一起发给我的邮箱

jiaxi120516@outlook.com

我在周末将会试图制作

# 修改内容

KernelSU有关：
- `fs/open.c` 中的 `faccessat` 方法
- `fs/exec.c` 中的 `do_execveat_common` 方法
- `fs/read_write.c` 中的 `vfs_read` 方法
- `stat.c` 中的 `vfs_fstatat` 方法

ManualHooks有关：
- `fs/open.c` 中的 `faccessat` 方法
- `fs/exec.c` 中的 `do_execve` 方法
- `fs/read_write.c` 中的 `SYSCALL_DEFINE3` 方法
- `stat.c` 中的 `vfs_fstatat` 方法
- `kernel/reboot.c` 中的 `SYSCALL_DEFINE4` 方法
- `kernel/sys.c` 中的 `setuid` 方法
- `security/selinux/hooks.c` 中的 `check_nnp_nosuid` 方法

KernelSU安全模式有关：
- `drivers/input/input.c` 中的 `input_handle_event` 方法

KernelSU模块有关：

- `security/selinux/hooks.c` 参考 [此commit](https://github.com/sticpaper/android_kernel_xiaomi_msm8998-ksu/commit/09a4672c0f521bf6b05daf24b207b125830a6fc5)

- `fs/namespace.c` 中的path_umount方法

## 特别鸣谢(排名不分前后)

- [tiann](https://github.com/tiann) / [KernelSU](https://github.com/tiann/KernelSU/)——KernelSU作者

- [rsuntk](https://github.com/rsuntk) / [KernelSU](https://github.com/rsuntk/KernelSU)——添加KernelSU在5系内核以下的支持

- [KernelSU-Next](https://github.com/KernelSU-Next/) / [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)——KernelSU-Next作者

- [SukiSU-Nova](https://github.com/SukiSU-Nova) / [SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)——SukiSU-Nova作者

- [Baka-SU](https://github.com/Baka-SU) / [BakaSU](https://github.com/Baka-SU/BakaSU)——添加SukiSU-Nova在5系内核以下的支持

- [Coconutat](https://github.com/Coconutat)——参与部分项目维护工作

- [dabao1955](https://github.com/dabao1955) / [KernelSU_General_porting_guide](https://github.com/dabao1955/KernelSU_General_porting_guide)——编译KernelSU内核的基础教程

- [xfy2412](https://github.com/xfy2412)——提供华为Nova4的KernelSU和SukiSU-Nova支持

- [xqlpx](https://github.com/xqlpx)——提供华为Nova3i的RKSU支持

- [Phoenix](https://github.com/mah1618)——提供华为平板M3青春版的KernelSU-Next支持

- [841973620](https://github.com/Z841973620)——提供华为P20的KernelSU支持

- [zknsmsw](https://github.com/zknsmsw)——提供华为Mate20Pro的RKSU支持

- [misaka1145](https://github.com/zfgysyuef)——提供SuSFS v2.2.0支持和修复无法获取Root的思路

- [QiTianCatKiss](https://github.com/QiTianCatKiss) / [kernel_huawei_enjoy8_msm8937](https://github.com/QiTianCatKiss/kernel_huawei_enjoy8_msm8937)——提供华为畅享8的BakaSU支持

- [yorgirisr](https://github.com/yorgirisr) / [android_kernel_huawei_kirin710_BakaSU-Legacy-ReSukiSU](https://github.com/yorgirisr/android_kernel_huawei_kirin710_BakaSU-Legacy-ReSukiSU)——提供华为Nova3i的BakaSU支持
