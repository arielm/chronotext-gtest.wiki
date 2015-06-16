**Prerequisites:**
- iOS: device connected and accessible via [`ios-deploy`](https://github.com/phonegap/ios-deploy)
- Android: device connected and accessible via [`adb`](http://developer.android.com/tools/help/adb.html)
- Emscripten: [`node`](https://nodejs.org) accessible from the command-line

**Starting point:**
- [Building instructions](Building instructions)
- Emscripten: apply this [tiny patch](https://github.com/arielm/chronotext-gtest/blob/master/patches/emscripten-1.32.0/patch.diff) to [1.32.0](https://github.com/kripken/emscripten/tree/1.32.0)
- Define the `GTEST_ROOT` variable, e.g.  
`export GTEST_ROOT=~/DEV/chronotext-gtest`

Build and run [HelloGTest.cpp](../blob/master/test/HelloGTest.cpp) on the relevant platforms:
```
cd test

ctest -S run.cmake -VV -DPLATFORM=osx
ctest -S run.cmake -VV -DPLATFORM=ios
ctest -S run.cmake -VV -DPLATFORM=android
ctest -S run.cmake -VV -DPLATFORM=emscripten
```

Expected output:
```
Running main() from gtest_main.cc
[==========] Running 1 test from 1 test case.
[----------] Global test environment set-up.
[----------] 1 test from MathTest
[ RUN      ] MathTest.TwoPlusTwoEqualsFour
[       OK ] MathTest.TwoPlusTwoEqualsFour (0 ms)
[----------] 1 test from MathTest (2 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test case ran. (10 ms total)
[  PASSED  ] 1 test.
```

**Roadmap**
- Building and running Google's [official test-suite](https://github.com/arielm/googletest/tree/patches/test) on all the relevant platforms.