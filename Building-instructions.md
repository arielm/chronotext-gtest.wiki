**Prerequisites (alternative versions may work)**
- Development environment:
  - OSX 10.10.3
  - [CMake 3.3.0-rc2](http://www.cmake.org)
- OSX and iOS platforms:
  - XCode 6.3.1 (clang 3.6)
  - [Command-line tools](https://developer.apple.com/downloads)
- Android platform:
  - [NDK r10e](https://developer.android.com/tools/sdk/ndk) (GCC 4.9)
  - [SDK Tools r24.2.0](http://developer.android.com/tools/sdk/tools-notes.html), with SDK Platform 16
- Emscripten platform:
  - [1.33.0](https://github.com/kripken/emscripten/tree/1.33.0) built [manually](https://kripken.github.io/emscripten-site/docs/building_from_source/building_emscripten_from_source_on_mac_os_x.html)
- Windows/MXE platform:
  - [MXE](http://mxe.cc) (tested with [5080308e17](https://github.com/mxe/mxe/tree/5080308e17))
  - [Wine 1.6.2](https://www.winehq.org)

**Starting point**
- Android: define the `NDK_PATH` variable, e.g.  
  `export NDK_PATH=~/DEV/android-ndk`
- Emscripten: define the `EMSCRIPTEN_PATH` variable, e.g.  
  `export EMSCRIPTEN_PATH=~/DEV/emscripten`
- Windows/MXE: define the `MXE_PATH` variable, e.g.  
  `export MXE_PATH=~/DEV/mxe`

1) Download and unpack GoogleTest:
```
cd chronotext-gtest
source setup.sh
```

2) Build for the relevant platforms:
```
./build-osx.sh
./build-ios.sh
./build-android.sh
./build-emscripten.sh
./build-mxe.sh
```

**Notes:**
- The following static libs are built by default (packaged by platform, in the `dist` folder):
  - `gtest`
  - `gtest_main`
- Edit any of the `build-*.sh` files in order to build the tests:
  - `cmake` should be invoked with `-Dgtest_build_tests=ON`
- [Ninja 1.5.3](https://martine.github.io/ninja) is currently used, but not mandatory. In order to disable it:
  - `cmake` should be invoked without `-G Ninja`
- Emscripten: be sure to properly include `cxxabi.h`, e.g.
  - `ln -s "$EMSCRIPTEN_PATH/system/lib/libcxxabi/include/cxxabi.h" "$EMSCRIPTEN_PATH/system/local/include/"`
- Windows/MXE:
  - Make MXE with a `settings.mk` such as:
  ```
  MXE_TARGETS := i686-w64-mingw32.static
  LOCAL_PKG_LIST := gcc zlib
  .DEFAULT local-pkg-list:
  local-pkg-list: $(LOCAL_PKG_LIST)
  ```
  - It is also possible to use [this docker container](https://github.com/thewtex/cross-compilers/tree/master/windows-x86) via [boot2docker 1.7.0](http://boot2docker.io) with a volume mounted under `/root`, e.g.  
  `run --rm -it -v ~/DEV:/root/DEV:rw thewtex/cross-compiler-windows-x86`