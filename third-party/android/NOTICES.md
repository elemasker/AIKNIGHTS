# Android 运行库许可 / Android runtime licenses / Android ランタイムのライセンス

## Android NDK C++ runtime

The Android package includes `lib/arm64-v8a/libc++_shared.so` from the Android NDK. The corresponding LLVM license texts include the LLVM exceptions and legacy notices. [Android export template configuration](https://github.com/godotengine/godot/blob/ed1daf0bf001b61586d9930840f2f1394092c079/platform/android/java/app/config.gradle) · [Android LLVM source revision](https://android.googlesource.com/toolchain/llvm-project/+/5e96669f06077099aa41290cdb4c5e6fa0f59349/)

- [libc++](LLVM-libcxx-LICENSE.txt)
- [libc++abi](LLVM-libcxxabi-LICENSE.txt)
- [libunwind](LLVM-libunwind-LICENSE.txt)

## Java and Kotlin libraries

These libraries are included in the Android export template and are covered by the [Apache License, Version 2.0](../Apache-2.0.txt).

| Component | Copyright and upstream |
| --- | --- |
| AndroidX and its Android support compatibility classes | The Android Open Source Project. [AndroidX license](https://github.com/androidx/androidx/blob/androidx-main/LICENSE.txt) |
| Kotlin standard library | JetBrains s.r.o. and Kotlin Programming Language contributors. [Copyright notice](Kotlin-COPYRIGHT.txt) |
| Kotlin Coroutines | JetBrains s.r.o. and Kotlin Programming Language contributors. [License and copyright](https://github.com/Kotlin/kotlinx.coroutines/blob/master/LICENSE.txt) |
| JetBrains Java Annotations | JetBrains s.r.o. [JetBrains Annotations license](https://github.com/JetBrains/java-annotations/blob/master/LICENSE.txt) |
| JSpecify annotations | The JSpecify Authors. [License](https://github.com/jspecify/jspecify/blob/v1.0.0/LICENSE) · [Copyright in source](https://github.com/jspecify/jspecify/blob/v1.0.0/src/main/java/org/jspecify/annotations/NullMarked.java) |
| Guava ListenableFuture | The Guava Authors. [Copyright and license in source](https://github.com/google/guava/blob/master/futures/listenablefuture1/src/com/google/common/util/concurrent/ListenableFuture.java) |
