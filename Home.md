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