# Building the components used by Gluon Substrate

To create a native image, Gluon Substrate (and the GluonFX plugins on top of
it) relies on a number of binary components that it downloads on demand.
This document lists those components, where their sources are, and how to
build each of them from the command line, for the versions that are set in
[`Constants.java`](src/main/java/com/gluonhq/substrate/Constants.java).

The commands below are the ones run by the Gluon build jobs, with the paths
that were specific to the build machines replaced by variables. They are tied
to the toolchain versions that were current when each component was built;
those versions are listed for every component.

## Components

| Component                 | Version           | Sources                                                          | Binaries                                                       |
|---------------------------|-------------------|------------------------------------------------------------------|----------------------------------------------------------------|
| [GraalVM](#1-graalvm)     | `22.1.0.1-Final`  | [gluonhq/graal], tag `gluon-22.1.0.1-Final`                      | [GitHub release][graal-release]                                |
| [Java static libraries](#2-java-static-libraries) | `18-ea+prep18-9`  | [johanvos/mobile], tag `prep18-9`        | `https://download2.gluonhq.com/substrate/staticjdk/`           |
| [clibs](#3-clibs)         | `27`              | [gluonhq/graal] (SubstrateVM native sources) and [libffi]        | `https://download2.gluonhq.com/substrate/clibs/`               |
| [sysroot](#4-sysroot-for-linux-aarch64) | `20210424` | —                                                         | `https://download2.gluonhq.com/substrate/sysroot/`             |
| [JavaFX static SDK](#5-javafx-static-sdk) | `21-ea+11.3` | [gluonhq/jfx-static]                                  | `https://download2.gluonhq.com/substrate/javafxstaticsdk/`     |

The versions correspond to these constants:

```
DEFAULT_JAVA_STATIC_SDK_VERSION   = "18-ea+prep18-9"
DEFAULT_JAVAFX_STATIC_SDK_VERSION = "21-ea+11.3"
DEFAULT_SYSROOT_VERSION           = "20210424"
DEFAULT_CLIBS_VERSION             = "27"
```

### What each target needs

| Target                         | Build host            | GraalVM | Java static libraries  | clibs                  | sysroot | JavaFX static SDK         |
|--------------------------------|-----------------------|---------|------------------------|------------------------|---------|---------------------------|
| iOS (`ios-arm64`)              | macOS                 | host    | `ios-arm64`            | `ios-arm64`            |         | `ios-arm64`               |
| iOS simulator (`ios-x86_64`)   | macOS                 | host    | `ios-x86_64`           | `ios-x86_64`           |         | `ios-arm64` (same zip as iOS) |
| Android (`android-aarch64`)    | Linux x86_64          | host    | `android-aarch64`      | `android-aarch64`      |         | `android-aarch64`         |
| Linux AArch64, cross-compiled  | Linux x86_64          | host    | `linux-aarch64`        | `linux-aarch64`        | yes     | `linux-aarch64` (monocle) |
| macOS x86_64 / AArch64         | same as target        | host    | included in GraalVM    | included in GraalVM    |         | `darwin-x86_64` / `darwin-aarch64` |
| Linux x86_64                   | same as target        | host    | included in GraalVM    | included in GraalVM    |         | `linux-x86_64`            |
| Windows x86_64                 | same as target        | host    | included in GraalVM    | included in GraalVM    |         | `windows-x86_64`          |

For the desktop targets, GraalVM and the JavaFX static SDK are all that is
needed: the Java static libraries (`lib/static/<os>-<arch>`) and the clibs
(`lib/svm/clibraries/<os>-<arch>`) are part of the GraalVM distribution.

For iOS, Android and Linux AArch64, the native image is cross-compiled with
the GraalVM of the build host, and linked against Java static libraries and
clibs that were built for the target.

## 1. GraalVM

* Sources: [gluonhq/graal], tag `gluon-22.1.0.1-Final`
  (commit `08e1c57bc6b6de932b0faed2f49b21a1a54a39fe`).
* Binaries: [GraalVM CE Gluon 22.1.0.1-Final][graal-release], for Java 11 and
  Java 17, on Linux x86_64, macOS x86_64, macOS AArch64 (`darwin-m1`) and
  Windows x86_64.
* Build definition: the GitHub workflows in the same repository, at the same
  tag:
  [`gluon_release.yml`](https://github.com/gluonhq/graal/blob/gluon-22.1.0.1-Final/.github/workflows/gluon_release.yml)
  (Linux, macOS x86_64, Windows) and
  [`gluon_build_m1.yml`](https://github.com/gluonhq/graal/blob/gluon-22.1.0.1-Final/.github/workflows/gluon_build_m1.yml)
  (macOS AArch64).

### Requirements

| Host           | Used for the release                                                     |
|----------------|--------------------------------------------------------------------------|
| Linux x86_64   | Ubuntu 20.04 (gcc 9.3)                                                   |
| macOS x86_64   | macOS 10.15, Xcode command line tools                                    |
| macOS AArch64  | Apple silicon machine, shell started with `arch -arch arm64e /bin/bash`  |
| Windows x86_64 | Windows Server 2019, Visual Studio 2019 (x64 developer shell)            |

On all hosts:

* `git` and Python 3.9.
* [mx](https://github.com/graalvm/mx), the GraalVM build tool. The release was
  built with the `master` branch of mx as of June 8th, 2022. A current `master`
  is unlikely to build GraalVM 22.1, so check out a revision from that date
  (for instance `0336d0917d9cef3df0689a749365f8fbfdb03cac`).
* A JVMCI-enabled JDK (labsjdk) `jvmci-22.1-b06`: `labsjdk-ce-11` is
  `ce-11.0.15+10-jvmci-22.1-b06` and `labsjdk-ce-17` is
  `ce-17.0.3+7-jvmci-22.1-b06`. It is downloaded with `mx fetch-jdk`, see below.

### Build steps (Linux and macOS)

```
git clone https://github.com/gluonhq/graal.git
cd graal
git checkout gluon-22.1.0.1-Final

git clone https://github.com/graalvm/mx.git
git -C mx checkout 0336d0917d9cef3df0689a749365f8fbfdb03cac
export MX_PATH=$(pwd)/mx
export MX_PYTHON=python3.9

# 11 or 17
JDK_VERSION=17
mkdir jdk-dl
$MX_PATH/mx fetch-jdk --java-distribution labsjdk-ce-$JDK_VERSION --to jdk-dl --alias $(pwd)/jdk

export JAVA_HOME=$(pwd)/jdk                   # Linux
export JAVA_HOME=$(pwd)/jdk/Contents/Home     # macOS

export DISABLE_LIBPOLYGLOT=true
export DISABLE_POLYGLOT=true
export FORCE_BASH_LAUNCHERS=false

cd vm
$MX_PATH/mx --dy /substratevm build
GRAALVM_HOME=$($MX_PATH/mx --dy /substratevm graalvm-home)
```

`GRAALVM_HOME` now points to the GraalVM distribution, which includes
`native-image`.

For the release, the top-level directory of the distribution is renamed to
`graalvm-svm-java<11|17>-<linux|darwin|darwin-m1>-gluon-22.1.0.1-Final`,
the line `VENDOR=Gluon` is appended to its `release` file
(`Contents/Home/release` on macOS), and the directory is packed with
`tar -czvf`.

### Build steps (Windows)

From a Visual Studio x64 developer PowerShell, in the `graal` directory, and
after cloning mx as above:

```
$env:MX_PATH = "$pwd\mx"
mkdir jdk-dl
iex "$env:MX_PATH\mx.cmd fetch-jdk --java-distribution labsjdk-ce-17 --to jdk-dl --alias $pwd\jdk"

$env:JAVA_HOME = "$pwd\jdk"
$env:DEFAULT_DYNAMIC_IMPORTS = "/substratevm,/tools"
$env:EXCLUDE_COMPONENTS = "nju,llp,dis,pbm,llmulrl"
$env:FORCE_BASH_LAUNCHERS = "polyglot"
$env:SKIP_LIBRARIES = "polyglot"

cd vm
iex "$env:MX_PATH\mx.cmd build"
$GRAALVM_HOME = ((iex "$env:MX_PATH\mx.cmd graalvm-home") | Out-String).trim()
```

The directory is renamed to `graalvm-svm-java<11|17>-windows-gluon-22.1.0.1-Final`,
`VENDOR=Gluon` is appended to its `release` file, and it is packed as a zip.

### Linux, Java 17: Java static libraries

In the Linux distribution for Java 17, the Java static libraries under
`lib/static/linux-amd64/glibc` are replaced with libraries built from
[graalvm/labs-openjdk-17](https://github.com/graalvm/labs-openjdk-17), tag
`jvmci-22.1-b06`, on the same Ubuntu 20.04 host (gcc 9.3):

```
sudo apt install libx11-dev libxext-dev libxrender-dev libxrandr-dev libxtst-dev libxt-dev libcups2-dev libasound2-dev

git clone --depth 1 --branch jvmci-22.1-b06 https://github.com/graalvm/labs-openjdk-17.git
cd labs-openjdk-17
sh configure --with-conf-name=labsjdk --with-version-opt=jvmci-22.1-b06 --with-native-debug-symbols=none --with-version-pre= \
    '--with-vendor-name=GraalVM Community' --with-vendor-url=https://www.graalvm.org/ \
    --with-vendor-bug-url=https://github.com/oracle/graal/issues --with-vendor-vm-bug-url=https://github.com/oracle/graal/issues
make CONF_NAME=labsjdk static-libs-image

rm $GRAALVM_HOME/lib/static/linux-amd64/glibc/*.a
cp build/labsjdk/images/static-libs/lib/* $GRAALVM_HOME/lib/static/linux-amd64/glibc/
```

## 2. Java static libraries

The static libraries of the JDK (`libjava.a`, `libnet.a`, `libnio.a`,
`libzip.a`, ...) for iOS and Android are built from the OpenJDK Mobile
project. The ones for Linux AArch64 are taken from an existing labsjdk
distribution, see [below](#linux-aarch64).

* Sources: [johanvos/mobile] (a fork of [openjdk/mobile](https://github.com/openjdk/mobile)),
  tag [`prep18-9`](https://github.com/johanvos/mobile/releases/tag/prep18-9)
  (commit `65db66f6d9c46c4bd0eaea87ac6ff3e035d43d49`).
* Binaries: `https://download2.gluonhq.com/substrate/staticjdk/staticjdk-<target>-gvm-18-ea+prep18-9.zip`,
  where `<target>` is `ios-arm64`, `ios-x86_64`, `android-aarch64` or
  `linux-aarch64`.

Get the sources:

```
git clone https://github.com/johanvos/mobile.git
cd mobile
git checkout prep18-9
```

In the following, `MAJOR_VERSION=18` and `TAG=prep18-9`.

### iOS and iOS simulator

Requirements, as used for the published binaries:

* macOS x86_64 (10.15) with Xcode 12.4 (Apple clang 12.0.0), including the
  iPhoneOS and iPhoneSimulator SDKs.
* autoconf 2.69.
* A JDK 18 as boot JDK, with `JAVA_HOME` pointing to it.
* The CUPS headers (CUPS 2.1.2 sources unpacked in `CUPS_DIR`). They are only
  needed to pass the configure step.

```
export JAVA_HOME=/path/to/jdk-18
CUPS_DIR=/opt/cups-2.1.2
XCODE_PLATFORMS=/Applications/Xcode.app/Contents/Developer/Platforms
```

**iOS (arm64)**

```
IOS_PLATFORM=$XCODE_PLATFORMS/iPhoneOS.platform/Developer
IOS_SDK=$IOS_PLATFORM/SDKs/iPhoneOS.sdk

sh configure \
--enable-option-checking=fatal \
--openjdk-target=aarch64-macos-ios \
--disable-warnings-as-errors \
--enable-headless-only \
--with-boot-jdk=$JAVA_HOME \
--with-build-jdk=$JAVA_HOME \
--with-debug-level=release \
--with-extra-cflags="-arch arm64 -Wno-implicit-function-declaration -Wno-unused-parameter -miphoneos-version-min=8.0.0" \
--with-extra-cxxflags="-arch arm64 -Wno-implicit-function-declaration -Wno-unused-parameter -miphoneos-version-min=8.0.0" \
--with-extra-ldflags="-arch arm64 -miphoneos-version-min=8.0.0 -L$IOS_SDK/usr/lib -L$IOS_SDK/usr/lib/system" \
--with-sys-root=$IOS_SDK \
--with-tools-dir=$IOS_PLATFORM/usr/bin \
--disable-precompiled-headers \
--with-cups-include=$CUPS_DIR

cd build/ios-aarch64-server-release
make static-libs-image

mkdir -p staticjdk/lib/static
cp images/static-libs/lib/*.a staticjdk/lib/static/
zip -r staticjdk-ios-arm64-gvm-${MAJOR_VERSION}-ea+${TAG}.zip staticjdk
cd ../..
```

**iOS simulator (x86_64)**

```
IOS_PLATFORM=$XCODE_PLATFORMS/iPhoneSimulator.platform/Developer
IOS_SDK=$IOS_PLATFORM/SDKs/iPhoneSimulator.sdk

sh configure \
--enable-option-checking=fatal \
--openjdk-target=x86_64-macos-ios \
--disable-warnings-as-errors \
--enable-headless-only \
--with-boot-jdk=$JAVA_HOME \
--with-build-jdk=$JAVA_HOME \
--with-debug-level=release \
--with-extra-cflags="-arch x86_64 -Wno-implicit-function-declaration -Wno-unused-parameter -miphoneos-version-min=8.0.0" \
--with-extra-cxxflags="-arch x86_64 -Wno-implicit-function-declaration -Wno-unused-parameter -miphoneos-version-min=8.0.0" \
--with-extra-ldflags="-arch x86_64 -miphoneos-version-min=8.0.0 -L$IOS_SDK/usr/lib -L$IOS_SDK/usr/lib/system" \
--with-sys-root=$IOS_SDK \
--with-tools-dir=$IOS_PLATFORM/usr/bin \
--disable-precompiled-headers \
--with-cups-include=$CUPS_DIR

cd build/ios-x86_64-server-release
make static-libs-image

mkdir -p staticjdk/lib/static
cp images/static-libs/lib/*.a staticjdk/lib/static/
zip -r staticjdk-ios-x86_64-gvm-${MAJOR_VERSION}-ea+${TAG}.zip staticjdk
cd ../..
```

Run `git clean -d -x -f` before configuring if the source tree was used for a
previous build.

### Android

Requirements, as used for the published binaries:

* Linux x86_64 (Ubuntu), autoconf 2.69, and the regular
  [OpenJDK build dependencies](https://github.com/openjdk/jdk/blob/master/doc/building.md)
  (including the CUPS headers).
* Android NDK r20 (clang 8.0.7).
* JDK 18 (18+36) as boot JDK.

```
export JAVA_HOME=/opt/jdk-18
ANDROID_NDK=/opt/android-ndk-r20
NDK_TOOLCHAIN=$ANDROID_NDK/toolchains/llvm/prebuilt/linux-x86_64

bash configure \
--with-boot-jdk=$JAVA_HOME \
--with-build-jdk=$JAVA_HOME \
--with-toolchain-path=$NDK_TOOLCHAIN/bin \
--with-sysroot=$NDK_TOOLCHAIN/sysroot \
--with-toolchain-type=clang \
--host=aarch64-linux-android \
--target=aarch64-linux-android

cd build/android-aarch64-server-release
make static-libs-image

mkdir -p staticjdk/lib/static
cp images/static-libs/lib/*.a staticjdk/lib/static/
zip -r staticjdk-android-aarch64-gvm-${MAJOR_VERSION}-ea+${TAG}.zip staticjdk
```

### Linux AArch64

These libraries are not compiled: they are copied from the labsjdk
distribution for Linux AArch64,
[`labsjdk-ce-17.0.2+8-jvmci-22.0-b05`](https://github.com/graalvm/labs-openjdk-17/releases/tag/jvmci-22.0-b05),
which is built from [graalvm/labs-openjdk-17](https://github.com/graalvm/labs-openjdk-17),
tag `jvmci-22.0-b05`.

```
LABSJDK_TAG=jvmci-22.0-b05
LABSJDK_VERSION=17.0.2+8

mkdir labs-staticjdk
wget https://github.com/graalvm/labs-openjdk-17/releases/download/${LABSJDK_TAG}/labsjdk-ce-${LABSJDK_VERSION}-${LABSJDK_TAG}-linux-aarch64.tar.gz
tar -xf labsjdk-ce-${LABSJDK_VERSION}-${LABSJDK_TAG}-linux-aarch64.tar.gz --strip-components=1 -C labs-staticjdk

mkdir -p staticjdk/lib/static
cp labs-staticjdk/lib/static/linux-aarch64/glibc/*.a staticjdk/lib/static/
zip -r staticjdk-linux-aarch64-gvm-${MAJOR_VERSION}-ea+${TAG}.zip staticjdk
```

### Result

In all cases the zip contains a single `staticjdk/lib/static` directory with
the static libraries.

## 3. clibs

The clibs are the small native libraries that SubstrateVM links into every
native image (`libjvm.a`, `liblibchelper.a`, `libdarwin.a`) plus `libffi.a`.
GraalVM ships them only for its own host platform, so they have to be
cross-compiled for iOS, Android and Linux AArch64.

* Sources: the SubstrateVM native projects in [gluonhq/graal], under
  `substratevm/src`:
  `com.oracle.svm.native.jvm.posix`, `com.oracle.svm.native.libchelper` and
  `com.oracle.svm.native.darwin`; and [libffi].
* Binaries: `https://download2.gluonhq.com/substrate/clibs/<target>-ea+27.zip`,
  where `<target>` is `ios-arm64`, `ios-x86_64`, `android-aarch64` or
  `linux-aarch64`.

In the following, `GRAAL` points to a checkout of [gluonhq/graal] at the tag
`gluon-22.1.0.1-Final` (the same sources as [GraalVM](#1-graalvm); it doesn't
need to be built), and `BUILD_NUMBER=27`. Run the commands from an empty work
directory.

### iOS and iOS simulator

Requirements: macOS with Xcode (iPhoneOS and iPhoneSimulator SDKs), a JDK
for the JNI headers (JDK 13 was used), and Python 3 for libffi.

**libffi**

`libffi.a` is built first, with the Xcode project that is included in the
libffi sources. These are the steps for libffi 3.4.2:

```
LIBFFI_VERSION=3.4.2
curl -LO https://github.com/libffi/libffi/releases/download/v$LIBFFI_VERSION/libffi-$LIBFFI_VERSION.tar.gz
tar xf libffi-$LIBFFI_VERSION.tar.gz
cd libffi-$LIBFFI_VERSION

python3 generate-darwin-source-and-headers.py --only-ios

# iOS
xcodebuild -project libffi.xcodeproj -scheme libffi-iOS -sdk iphoneos \
    -configuration Release -arch arm64 SYMROOT=$(pwd)/build build

# iOS simulator
xcodebuild -project libffi.xcodeproj -scheme libffi-iOS -sdk iphonesimulator \
    -configuration Release -arch x86_64 SYMROOT=$(pwd)/build build

cd ..
```

The results are `libffi-$LIBFFI_VERSION/build/Release-iphoneos/libffi.a` and
`libffi-$LIBFFI_VERSION/build/Release-iphonesimulator/libffi.a`.

The `libffi.a` in the published zips was built the same way from an older
libffi (3.2.1, with a minimum iOS version of 7.0). The script that generates
the sources in that version requires Python 2.

**clibs**

```
export JAVA_HOME=/opt/jdk-13
GRAAL=/path/to/graal
XCODE_PLATFORMS=/Applications/Xcode.app/Contents/Developer/Platforms

# iOS
ARCH=arm64
IOS_SDK=$XCODE_PLATFORMS/iPhoneOS.platform/Developer/SDKs/iPhoneOS.sdk

# or iOS simulator
ARCH=x86_64
IOS_SDK=$XCODE_PLATFORMS/iPhoneSimulator.platform/Developer/SDKs/iPhoneSimulator.sdk
```

```
CFLAGS="-xobjective-c -arch $ARCH -mios-version-min=11.0 -isysroot $IOS_SDK -I$JAVA_HOME/include -I$JAVA_HOME/include/darwin"
GRAALLC=$GRAAL/substratevm/src/com.oracle.svm.native.libchelper
GRAALD=$GRAAL/substratevm/src/com.oracle.svm.native.darwin

mkdir libs

# libjvm.a
mkdir libjvmobj
clang $CFLAGS -c -o libjvmobj/JvmFuncs.o \
    $GRAAL/substratevm/src/com.oracle.svm.native.jvm.posix/src/JvmFuncs.c
ar r libs/libjvm.a libjvmobj/JvmFuncs.o

# libffi.a, from the previous step (Release-iphonesimulator for the simulator)
cp libffi-$LIBFFI_VERSION/build/Release-iphoneos/libffi.a libs

# liblibchelper.a
mkdir libchelperobj
cd libchelperobj
clang $CFLAGS -I$GRAALLC/include -c \
    $GRAALLC/src/codeSynchronization.c \
    $GRAALLC/src/cSunMiscSignal.c \
    $GRAALLC/src/getEnviron.c \
    $GRAALLC/src/timeZone.c \
    $GRAALLC/src/macrosAsFunctions.c
ar r ../libs/liblibchelper.a *
cd ..

# libdarwin.a
mkdir libdarwinobj
cd libdarwinobj
clang $CFLAGS -I$GRAALLC/include -c $GRAALD/src/foundation.c
ar r ../libs/libdarwin.a *
cd ..

cd libs
zip ../ios-$ARCH-ea+$BUILD_NUMBER.zip *
cd ..
```

The zip contains `libdarwin.a`, `libffi.a`, `libjvm.a` and `liblibchelper.a`.

On iOS, `libjvm.a` doesn't include the fallback implementations of the
`JVM_*` functions: Substrate compiles them into every application, from
[`JvmFuncsFallbacks.c`](src/main/resources/native/ios/JvmFuncsFallbacks.c).

### Android

Requirements: Linux x86_64 with the Android NDK r20b.

On Android, `libjvm.a` includes the fallback implementations of the `JVM_*`
functions that the Java static libraries reference and SubstrateVM doesn't
implement. Their source, `JvmFuncsFallbacks.c`, is not in the Graal
repository: it is generated during the GraalVM build (`mx build`, see
`JvmFuncsFallbacksBuildTask` in `substratevm/mx.substratevm/mx_substratevm.py`)
from the list of undefined `JVM_*` symbols in the static libraries of the JDK
used for that build. The file that was used for version 27, generated with
JDK 11, is available in this repository:
[`docs/clibs/android/JvmFuncsFallbacks.c`](docs/clibs/android/JvmFuncsFallbacks.c).

```
GRAAL=/path/to/graal
ANDROID_NDK=/opt/android-ndk-r20b
export LPATH=$ANDROID_NDK/toolchains/llvm/prebuilt/linux-x86_64/bin
export PATH=$LPATH:$PATH

JVM_FALLBACKS=/path/to/substrate/docs/clibs/android/JvmFuncsFallbacks.c

mkdir libs

# libjvm.a
mkdir libjvmobj
aarch64-linux-android21-clang -c -o libjvmobj/JvmFuncs.o -DANDROID -DJNI_VERSION_9 \
    $GRAAL/substratevm/src/com.oracle.svm.native.jvm.posix/src/JvmFuncs.c
aarch64-linux-android21-clang -c -o libjvmobj/JvmFuncsFallbacks.o -DANDROID -DJNI_VERSION_9 \
    $JVM_FALLBACKS
aarch64-linux-android-ar r libs/libjvm.a libjvmobj/JvmFuncs.o libjvmobj/JvmFuncsFallbacks.o

# libffi.a
wget ftp://sourceware.org/pub/libffi/libffi-3.2.1.tar.gz
tar xzf libffi-3.2.1.tar.gz
cd libffi-3.2.1
bash configure --host=aarch64-linux-android \
    --prefix=`pwd`/aarch64-unknown-linux-android \
    CC=$LPATH/aarch64-linux-android21-clang
make
cp ./aarch64-unknown-linux-android/.libs/libffi.a ../libs
cd ..

# liblibchelper.a
GRAALLC=$GRAAL/substratevm/src/com.oracle.svm.native.libchelper
mkdir libchelperobj
cd libchelperobj
aarch64-linux-android21-clang -c -I$GRAALLC/include $GRAALLC/src/*.c
aarch64-linux-android-ar r ../libs/liblibchelper.a *
cd ..

cd libs
zip ../android-aarch64-ea+$BUILD_NUMBER.zip *
cd ..
```

The zip contains `libffi.a`, `libjvm.a` and `liblibchelper.a`.

### Linux AArch64

These clibs are not compiled: they are copied from the upstream GraalVM
Community distribution for Linux AArch64, Java 11. Version 27 was taken from
the dev build `22.2.0-dev-20220326_0133` of
[graalvm-ce-dev-builds](https://github.com/graalvm/graalvm-ce-dev-builds),
which is no longer available; the
[GraalVM CE 22.1.0](https://github.com/graalvm/graalvm-ce-builds/releases/tag/vm-22.1.0)
release is the closest one that is.

```
wget https://github.com/graalvm/graalvm-ce-builds/releases/download/vm-22.1.0/graalvm-ce-java11-linux-aarch64-22.1.0.tar.gz
tar -xzf graalvm-ce-java11-linux-aarch64-22.1.0.tar.gz

mkdir -p libs/include
cp -r graalvm-ce-java11-22.1.0/lib/svm/clibraries/linux-aarch64/. libs/

cd libs
zip -r ../linux-aarch64-ea+$BUILD_NUMBER.zip *
cd ..
```

The zip contains `libjvm.a`, `liblibchelper.a` and the `include` directory
(`aarch64cpufeatures.h`, `amd64cpufeatures.h`, `amd64hotspotcpuinfo.h`).

## 4. sysroot for Linux AArch64

When cross-compiling for Linux AArch64 from a Linux x86_64 host, the linker
needs the system libraries of the target. These come from a sysroot: a copy of
the `/lib` and `/usr` directories of an AArch64 Linux installation.

* Binaries: `https://download2.gluonhq.com/substrate/sysroot/aarch64sysroot-20210424.zip`

There are neither sources nor a build script for this component: it is a zip
of the system directories of an existing installation. A sysroot taken from
another AArch64 Linux installation, with the development packages that the
application links against, can be used instead by setting the `SYSROOT`
environment variable.

## 5. JavaFX static SDK

* Sources: [gluonhq/jfx-static]
* Binaries: `https://download2.gluonhq.com/substrate/javafxstaticsdk/openjfx-21-ea+11.3-<target>-static.zip`
  (`-static-monocle.zip` for the Monocle flavour, used for Linux AArch64).

The build is described in
[BUILD.md](https://github.com/gluonhq/jfx-static/blob/main/BUILD.md) in that
repository.

## Using your own builds

Substrate looks for each component in a fixed location, and only downloads it
when it is not found there. These are the locations, and the ways to point
Substrate to a different one:

| Component             | Default location                                                                | Override                                         |
|-----------------------|---------------------------------------------------------------------------------|--------------------------------------------------|
| GraalVM               | —                                                                               | `GRAALVM_HOME` environment variable              |
| Java static libraries | `~/.gluon/substrate/javaStaticSdk/18-ea+prep18-9/<os>-<arch>/staticjdk/lib/static` | `javalibspath` system property: the directory with the `.a` files |
| clibs                 | `$GRAALVM_HOME/lib/svm/clibraries/27/<os>-<arch>`                               | —                                                |
| sysroot               | `~/.gluon/substrate/sysroot/aarch64`                                            | `SYSROOT` environment variable                   |
| JavaFX static SDK     | `~/.gluon/substrate/javafxStaticSdk/21-ea+11.3/<os>-<arch>/sdk`                 | `JAVAFX_STATIC_SDK_PATH` environment variable: the `sdk` directory |

Notes:

* `<os>-<arch>` is the target name used in this document (`ios-arm64`,
  `android-aarch64`, ...), except for the clibs of the iOS simulator, where
  the directory is `ios-amd64`.
* The clibs are only downloaded when their directory is empty or missing.
  Unzip your own clibs zip in that directory before the first build, or
  replace its content.
* For the Java static libraries and the JavaFX static SDK, Substrate keeps a
  checksum of the files it has downloaded into the default location, and
  downloads them again if they change. To use your own build, don't replace
  the files in the default location: use the overrides in the table.
* With the GluonFX plugins, a different published version of the Java static
  libraries or of the JavaFX static SDK can be selected with the
  `javaStaticSdkVersion` and `javafxStaticSdkVersion` options.

[gluonhq/graal]: https://github.com/gluonhq/graal
[graal-release]: https://github.com/gluonhq/graal/releases/tag/gluon-22.1.0.1-Final
[johanvos/mobile]: https://github.com/johanvos/mobile
[gluonhq/jfx-static]: https://github.com/gluonhq/jfx-static
[libffi]: https://github.com/libffi/libffi
