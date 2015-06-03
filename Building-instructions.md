**Pre-requisites:**
- OSX 10.10.3 (other versions may work.)
  - It should be relatively straightforward to adapt to Linux platforms...
- OSX and iOS:
  - XCode 6.3.1 (other versions may work.)
  - [Command Line Tools](https://developer.apple.com/downloads) for your OSX + XCode pair.
- Android:
  - [NDK r10e](https://developer.android.com/tools/sdk/ndk) (any version supporting GCC 4.9 should work.)
  - [SDK Tools r24.2.0](http://developer.android.com/tools/sdk/tools-notes.html), with SDK Platform 16 (other versions may work.)
  - Define the `NDK_PATH` variable, e.g.  
    `export NDK_PATH=~/DEV/android-ndk`
- Emscripten:
  - [1.32](https://kripken.github.io/emscripten-site/docs/building_from_source/building_emscripten_from_source_on_mac_os_x.html) (other versions may work)
  - Define the `EMSCRIPTEN_PATH` variable, e.g.  
    `export EMSCRIPTEN_PATH=~/DEV/emscripten`  

1) Download and unpack Google Test:  
`./setup.sh`

2) Build for the platform of your choice:  
- `./build-macosx.sh`  
- `./build-ios.sh`  
- `./build-android.sh`  
- `./build-emscripten.sh`  

**Notes:**
- The following static libs are built by default (in the `lib` folder):
  - `gtest`
  - `gtest_main`
- Edit any of the `build-*.sh` files in order to build the tests:
  - `cmake` should be invoked with `-Dgtest_build_tests=ON`
- When building for Emscripten, be sure to properly include `cxxabi.h`, e.g.
  - `ln -s "$EMSCRIPTEN_PATH/system/lib/libcxxabi/include/cxxabi.h" "$EMSCRIPTEN_PATH/system/local/include/"`