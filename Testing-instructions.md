**Starting point:**
- [Building instructions](Building instructions)

**Pre-requisites:**
- Android: device connected and accessible via `adb`
- Define the `GTEST_PATH` variable, e.g.  
`export GTEST_PATH=~/Documents/chronotext-gtest`

1) `cd $GTEST_PATH/test`

2) Run [hello_gtest.cpp](../blob/master/test/hello_gtest.cpp) for the platform of your choice:
- `./run-macosx.sh`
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
- Roadmap (*old*):
  - Testing for iOS. Pre-requisite: device deployment capabilities (TODO: implement via [phonegap / ios-deploy](https://github.com/phonegap/ios-deploy).)
  - Using CMAKE for building and for deploying to devices.
- Roadmap (*updated*):
  - Rely on solutions like [Polly](https://github.com/ruslo/polly) and [Hunter](https://github.com/ruslo/hunter)...