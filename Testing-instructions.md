**Prerequisites:**
- iOS: device connected and accessible via [`ios-deploy`](https://github.com/phonegap/ios-deploy)
- Android: device connected and accessible via [`adb`](http://developer.android.com/tools/help/adb.html)
- Emscripten: [`node`](https://nodejs.org) accessible from the command-line

**Starting point:**
- [Building instructions](Building instructions)
- Define the `GTEST_ROOT` variable, e.g.  
`export GTEST_ROOT=~/DEV/chronotext-gtest`

1) `cd "$GTEST_ROOT/test"`

2) Build and run [HelloGTest.cpp](../blob/master/test/HelloGTest.cpp) on the target of your choice:
- `./run-osx.sh`
- `./run-ios.sh`
- `./run-android.sh`
- `./run-emscripten.sh`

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
- Building and running Google's [official test-suite](https://github.com/arielm/googletest/tree/patches/test) on all the supported targets.