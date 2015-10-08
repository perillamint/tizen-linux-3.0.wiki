##툴체인
```
git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/arm/arm-eabi-4.6
```

을 이용해 다운로드.

**주의: GCC 4.8 을 이용할 경우, 커널 패닉 문제가 발견되었음**

##Environment setup
```
export ARCH=arm
export CROSS_COMPILE=$(pwd)/arm-eabi-4.8/bin/arm-eabi-
```

##Build script
```
#!/bin/bash

if [[ ! -d imgbuild ]]; then
  mkdir imgbuild
fi

# Change it to point your cross toolchain installation
export ARCH=arm
export CROSS_COMPILE=~/arm-eabi-4.6/bin/arm-eabi-

cd linux-3.0
make -j9
make uImage
./scripts/mkmodimg.sh

# Binaries are ready here.

cd ..
mv linux-3.0/usr/tmp-mod/modules.img ./imgbuild/modules.img
cp linux-3.0/arch/arm/boot/uImage ./imgbuild/uImage

cd imgbuild
tar cvf boot.tar modules.img uImage
mv boot.tar ../
cd ..
rm -rfv imgbuild
```