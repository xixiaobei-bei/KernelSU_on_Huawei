# How to Build the 4.14 Kernel?

## Installing Dependencies

:::warning

Because newer versions of Ubuntu/Debian globally define the `yylloc` issue, only Ubuntu 18.04 to Ubuntu 22.04 are recommended (below Debian 13; these two are recommended).

If your system version is greater than 20.04, you need to install GCC 9 and set it as the default:

```shell
sudo apt install gcc-9
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 100
```

:::

### Installing Packages

Run:

```shell
sudo apt-get install libncurses5-dev libncurses-dev libssl-dev device-tree-compiler bc cpio lib32ncurses5-dev lib32z1 build-essential binutils bc bison build-essential ccache curl flex g++-multilib gcc-multilib git gnupg gperf imagemagick lib32ncurses5-dev lib32readline-dev lib32z1-dev liblz4-tool libncurses5 libncurses5-dev libsdl1.2-dev libssl-dev libxml2 libxml2-utils lzop pngcrush rsync schedtool squashfs-tools xsltproc zip zlib1g-dev git python2
```

### Obtaining GCC

```shell
git clone --depth=1 https://github.com/LineageOS/android_prebuilts_gcc_linux-x86_aarch64_aarch64-linux-android-4.9 aarch64-linux-android-4.9
```

:::tip

Huawei can only use the Aarch64 version.

:::

### Obtaining Clang

:::tip

Please execute the following commands in a directory in order. This directory should be in a fixed location rather than an arbitrary one, so that it can be reused for the next compilation. Of course, if you are only compiling this once, feel free to choose any directory.

:::

#### Setting Up the Directory Structure

Run:

```shell
mkdir -p prebuilts/gcc/linux-x86/aarch64
mkdir -p prebuilts/gcc/linux-x86/arm
mkdir -p prebuilts/clang/host/linux-x86
```

#### Downloading Additional GCC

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

### Downloading Clang

:::details For users who can directly access Google servers, run:

```shell
cd prebuilts/clang/host/linux-x86
wget -c https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86/+archive/3f889f9c9d42bae85728fa89ba5f92a01704fd83.tar.gz
tar -zxvf 3f889f9c9d42bae85728fa89ba5f92a01704fd83.tar.gz
cd ../../../../
```

:::

:::details If you cannot directly access Google servers, use the Git download + mirror source method

Run:

```shell
cd prebuilts/clang/host/
rm -r linux-x86
git clone https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86
cd linux-x86
git reset --hard 3f889f9c9d42bae85728fa89ba5f92a01704fd83
cd ../../../../
```

Replace `android.googlesource.com` with another mirror source.

:::

## Compilation

### Setting Default Python 2

```shell
sudo ln -sf /usr/bin/python2.7 /usr/bin/python
```

### Setting Environment Variables

```shell
export CLANG_PREBUILTS_PATH=dependency_directory/prebuilts/clang/host/linux-x86/clang-r346389c/
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:dependency_directory/prebuilts/clang/host/linux-x86/clang-r346389c/lib64/
export CROSS_COMPILE=aarch64-linux-android-
export ARCH=arm64
export PATH=dependency_directory/prebuilts/clang/host/linux-x86/clang-r346389c/bin:dependency_directory/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin:$PATH
```

### Optional: Disabling LTO

:::tip

Disabling LTO can improve compilation speed. For devices with less than 24 GB of memory, disabling LTO can avoid insufficient memory issues.

:::

In the defconfig, change the following:

```text
CONFIG_ARCH_SUPPORT_LTO_CLANG=y
CONFIG_LTO=y
CONFIG_LTO_CLANG=y
```

to:

```text
# CONFIG_ARCH_SUPPORT_LTO_CLANG is not set
# CONFIG_LTO is not set
# CONFIG_LTO_CLANG is not set
```

Then change:

```text
# CONFIG_LTO_NONE is not set
```

to

```text
CONFIG_LTO_NONE=y
```

### Compiling

Enter the following commands in the kernel source directory:

```shell
make ARCH=arm64 CROSS_COMPILE_ARM32=arm-linux-gnueabi- O=out CC="ccache clang" LLVM_IAS=0 defconfig_config_name (name only, without path)  
make ARCH=arm64 CROSS_COMPILE_ARM32=arm-linux-gnueabi- O=out CC="ccache clang" LLVM_IAS=0 -j$(nproc --all)
```

### Packaging

After compilation, there will be an `Image.gz` file in the `out/arch/arm64/boot/` path. Copy it to the `tools` folder at the root of the kernel source directory.

#### Modifying the pack_kernerimage_cmd.sh File

Change `--kernel kernel` to `--kernel Image.gz` to fix the filename issue.

If your SELinux is in permissive mode, change `androidboot.selinux=enforcing` to `androidboot.selinux=permissive`.

Modify `--os_patch_level 2020-01-01` to change the kernel build time.

#### Packaging

Run:

```shell
sh pack_kernerimage_cmd.sh
```

Then a `kernel.img` file will appear in this directory. Flash it to the kernel partition using fastboot.