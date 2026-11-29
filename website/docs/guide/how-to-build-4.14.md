# 如何编译4.14内核？

## 安装依赖

:::warning

由于Ubuntu/Debian高版本全局定义`yylloc`问题，所以只推荐使用Ubuntu18.04到Ubuntu22.04（Debian13以下，推荐这两个版本）

如果你的系统版本大于20.04,需要安装GCC9并设为默认：

```shell
sudo apt install gcc-9
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 100
```

:::
### 安装软件包

运行：

```shell
sudo apt-get install libncurses5-dev libncurses-dev libssl-dev device-tree-compiler bc cpio lib32ncurses5-dev lib32z1 build-essential binutils bc bison build-essential ccache curl flex g++-multilib gcc-multilib git gnupg gperf imagemagick lib32ncurses5-dev lib32readline-dev lib32z1-dev liblz4-tool libncurses5 libncurses5-dev libsdl1.2-dev libssl-dev libxml2 libxml2-utils lzop pngcrush rsync schedtool squashfs-tools xsltproc zip zlib1g-dev git python2
```

### 获取GCC

```shell
git clone --depth=1 https://github.com/LineageOS/android_prebuilts_gcc_linux-x86_aarch64_aarch64-linux-android-4.9 aarch64-linux-android-4.9
```

:::tip

华为只能用Aarch64版本

:::

### 获取Clang

:::tip

请在一个目录按照顺序执行以下命令，此目录应处于一个固定目录而非一个随意的位置，以便于下次编译时使用。当然，如果你只是为了本次编译，请随意选择一个目录。

:::

#### 建立目录结构

运行：

```shell
mkdir -p prebuilts/gcc/linux-x86/aarch64
mkdir -p prebuilts/gcc/linux-x86/arm
mkdir -p prebuilts/clang/host/linux-x86
```

#### 下载额外GCC

```shell
cd prebuilts/gcc/linux-x86/aarch64
git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9
cd aarch64-linux-android-4.9
git checkout 84fb09fafc92a3d9b4d160f049d46c3c784cc941
cd ../../arm
git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/arm/arm-linux-androideabi-4.9
cd arm-linux-androideabi-4.9
git checkout 5a8beef7b1aa2c8ca0dfe4a00358559d12dfa3b6
cd ../../../../../
```

### 下载Clang

:::details 对于可直连Google服务器的用户，运行：

```shell
cd prebuilts/clang/host/linux-x86
wget -c https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86/+archive/3f889f9c9d42bae85728fa89ba5f92a01704fd83.tar.gz
tar -zxvf 3f889f9c9d42bae85728fa89ba5f92a01704fd83.tar.gz
cd ../../../../
```

:::

:::details 若你无法直连Google服务器，请使用Git下载+换源方案

运行：

```shell
cd prebuilts/clang/host/
rm -r linux-x86
git clone https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86
cd linux-x86
git reset --hard 3f889f9c9d42bae85728fa89ba5f92a01704fd83
cd ../../../../
```

将其中的`android.googlesource.com`换为其他镜像源即可

:::

## 编译

### 设定默认Python2

```shell
sudo ln -sf /usr/bin/python2.7 /usr/bin/python
```

### 设置环境变量

```shell
export CLANG_PREBUILTS_PATH=依赖所在目录/prebuilts/clang/host/linux-x86/clang-r346389c/
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:依赖所在目录/prebuilts/clang/host/linux-x86/clang-r346389c/lib64/
export CROSS_COMPILE=aarch64-linux-android-
export ARCH=arm64
export PATH=依赖所在目录/prebuilts/clang/host/linux-x86/clang-r346389c/bin:依赖所在目录/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin:$PATH
```

### 可选：关闭LTO

:::tip

关闭LTO可以提高编译速度，且对于内存小于24GB的设备，关闭LTO可以避免内存不够问题。

:::

在defconfig中将以下内容：

```text
CONFIG_ARCH_SUPPORT_LTO_CLANG=y
CONFIG_LTO=y
CONFIG_LTO_CLANG=y
```

改为：

```text
# CONFIG_ARCH_SUPPORT_LTO_CLANG is not set
# CONFIG_LTO is not set
# CONFIG_LTO_CLANG is not set
```

随后将：

```text
# CONFIG_LTO_NONE is not set
```

改为

```text
CONFIG_LTO_NONE=y
```

### 编译

在内核源码目录输入命令：

```shell
make ARCH=arm64 CROSS_COMPILE_ARM32=arm-linux-gnueabi- O=out CC="ccache clang" LLVM_IAS=0 defconfig配置文件名字(只要名字，不要路径)  
make ARCH=arm64 CROSS_COMPILE_ARM32=arm-linux-gnueabi- O=out CC="ccache clang" LLVM_IAS=0 -j$(nproc --all)
```

### 打包

编译完后在out/arch/arm64/boot/路径下会有一个Image.gz文件，复制到内核根目录的tools文件夹

#### 更改pack_kernerimage_cmd.sh文件

更改`--kernel kernel`为`--kernel Image.gz`以修复文件名问题

如果你的SELinux为宽容模式，请将`androidboot.selinux=enforcing`改为`androidboot.selinux=permissive`

修改`--os_patch_level 2020-01-01`以更改内核编译时间

#### 打包

运行：

```shell
sh pack_kernerimage_cmd.sh
```

然后本目录会多出一个kernel.img文件，fastboot刷入kernel分区即可