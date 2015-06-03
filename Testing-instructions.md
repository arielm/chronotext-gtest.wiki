**Starting point:**
- [Building instructions](Building instructions)

**Pre-requisites:**
- iOS: device connected and accessible via [`ios-deploy`](https://github.com/phonegap/ios-deploy).
- Android: device connected and accessible via [`adb`](http://developer.android.com/tools/help/adb.html).
- Emscripten: [`node`](https://nodejs.org) accessible from the command-line.
- Define the `GTEST_PATH` variable, e.g.  
`export GTEST_PATH=~/DEV/chronotext-gtest`

1) `cd "$GTEST_PATH/test"`

2) Run [hello_gtest.cpp](../blob/master/test/hello_gtest.cpp) for the platform of your choice:
- `./run-macosx.sh`
- `./build-ios.sh`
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

**Notes**
- Roadmap:
  - Rely on solutions like [Polly](https://github.com/ruslo/polly) and [Hunter](https://github.com/ruslo/hunter)...