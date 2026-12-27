# 如何使用？

:::danger

Root 您的设备可能会使保修失效，如果操作不当可能会造成永久性损坏。 请务必在继续之前创建完整备份，阅读文档确保与您的设备兼容，遵循文档参考，准备好恢复计划。由操作不当导致的任何后果不由本项目作者（xixiaobei）及任何人负责！

:::

首先，您应该阅读支持设备列表：

|机型名称|机型代码|支持系统|支持情况|所需要求|
|:---:|:---:|:---:|:---:|:---:|
|Mate9 系列|MHA|HarmonyOS2.0、EMUI9.0|KernelSU、RKSU、KernelSU-Next、KernelSU-Next+DroidSpace(HarmonyOS2.0)、SukiSU-Nova、BakaSU|无|
|Mate10 系列|ALP|EMUI9.1、EMUI9.0|RKSU、SukiSU-Nova(EMUI9.1)|无|
|Mate10 Pro 系列|BLA|EMUI9.1、HarmonyOS2.0(SukiSU-Nova)|KernelSU、SukiSU-Nova(HarmonyOS2.0)|无|
|Mate20 系列|HMA|EMUI9.1|SukiSU-Nova|无|
|Mate20 Pro 系列|LYA|EMUI9.0|RKSU|无|
|MateRS 保时捷设计|NEO|EMUI9.0|RKSU|无|
|P10 系列|VTR|EMUI9.0、EMUI9.1、HarmonyOS2.0|KernelSU|无|
|P10 Plus 系列|VKY|EMUI9.0、HarmonyOS2.0|RKSU|无|
|P20 系列|EML|EMUI9.1|KernelSU|无|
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
|Nova 3i 系列|INE|EMUI9.1|RKSU、BakaSU|无|
|Nova4 系列|VCE|EMUI9.0、HarmonyOS3.0|KernelSU、SukiSU-Nova、RKSU|无|
|Nova4e 系列|MAR|EMUI10.0|RKSU|无|
|Nova 5i 系列|GLK|EMUI9.1|RKSU|无|
|Nova 5i Pro 系列|SPN|EMUI9.1|SukiSU-Nova|无|
|Nova 5 系列|SEA-AL00、SEA-TL00|EMUI9.1|RKSU|无|
|Nova 5 Pro 系列|SEA-AL10、SEA-TL10、SEA-TL10HKA|EMUI9.1、HarmonyOS4.0(SukiSU-Nova)|BakaSU、SukiSU-Nova(HarmonyOS4.0)|无|
|Nova 7 SE 系列|CDY|HarmonyOS2.0、HarmonyOS3.0|RKSU|无|
|畅享8 系列|LDN|EMUI8.0|BakaSU|无|
|畅享9 Plus 系列|JKM|EMUI9.1、HarmonyOS2.0|KernelSU|无|
|畅享9s 系列|POT|EMUI9.0|RKSU|无|
|畅享10 Plus 系列|STK|EMUI9.1|RKSU|无|
|畅享8 Plus 系列|FLA|EMUI9.1|RKSU|无|
|华为平板M3青春版 系列|CPN|LineageOS17.1|KernelSU-Next|[所需底包](https://www.coolapk.com/feed/62006426?s=MTU5NjM4YzUxYmZkYjY0ZzZhMTZkYjM2ega1621)|
|华为平板M5 系列|SHT|EMUI9.1|RKSU|无|

## 下载内核映像文件

### 通过GithubReleases下载

可以在[此页面](https://github.com/xixiaobei-bei/KernelSU_on_Huawei/releases)下载，选择最新Release找到对应文件点击下载即可

### 通过GithubAction下载开发版

:::warning

开发版没有被确定完全可用，可能包含未知的问题！

:::

:::tip

通过GithubAction下载需要登陆Github账号才可以显示下载按钮

:::

打开[本项目GithubAction页面](https://github.com/xixiaobei-bei/KernelSU_on_Huawei/actions)，选择左侧Action列表的Build Kernel板块，选择最新编译任务，然后找到设备对应的文件下载。

映像文件的命名规则如下：

`机型代码_底包版本_KernelSU类型(_DroidSpace)(_SuSFS_KPM)_SELinux状态`

例如：

`MHA_EMUI9.0_BakaSU_DroidSpace_SuSFS_KPM_PM.img`

代表支持MHA型号EMUI9.0底包设备支持带SuSFS、KPM和DroidSpace的BakaSU内核且SELinux状态为宽容

## 刷入内核映像文件

在电脑上下载[Platform-tools](https://developer.android.google.cn/tools/releases/platform-tools?hl=zh-cn)

随后将手机重启进入Fastboot模式，并确保设备已解锁BL

在Platform-tools工具目录下终端输入：

```bash
fastboot flash kernel <内核映像文件路径>
```

最后输入

```bash
fastboot reboot
```

以重启

## 安装管理器

设备重启后安装对应管理器即可获取Root权限，对应KernelSU分支对应的管理器见下表：
|KernelSU分支|对应管理器版本|下载链接|
|:---:|:---:|:---:|
|KernelSU|v0.9.2|[GithubRelease](https://github.com/tiann/KernelSU/releases/download/v0.9.2/KernelSU_v0.9.2_11682-release.apk)|
|RKSU|v3.0.0-30-legacy|[GithubReleases](https://github.com/rsuntk/KernelSU/releases/download/v3.0.0-30-legacy/KernelSU_v3.0.0-30-legacy_32334-release.apk)
|KernelSU-Next|最新版|[GithubReleases](https://github.com/KernelSU-Next/KernelSU-Next/releases)|
|SukiSU-Nova|4.1.2|[GithubReleases](https://github.com/SukiSU-Nova/SukiSU-Nova/releases/download/v4.1.2/SukiSU_v4.1.2_40545-release.apk)|
|BakaSU|最新版|[GithubActions](https://github.com/Baka-SU/BakaSU/actions/workflows/build-manager.yml)

:::tip

通过GithubAction下载需要登陆Github账号才可以显示下载按钮

:::
