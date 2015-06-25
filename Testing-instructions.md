**Prerequisites:**
- iOS: device connected and accessible via [`ios-deploy`](https://github.com/phonegap/ios-deploy)
- Android: device connected and accessible via [`adb`](http://developer.android.com/tools/help/adb.html)
- Emscripten: [`node`](https://nodejs.org) accessible from the command-line
- Windows (mxe): [this docker container](https://github.com/thewtex/cross-compilers/tree/master/windows-x86) accessible via [boot2docker](http://boot2docker.io)

**Starting point:**
- [Building instructions](Building instructions)
- Define the `GTEST_PATH` variable, e.g.  
  `export GTEST_PATH=~/DEV/chronotext-gtest`

Build and run a couple of C++ tests (e.g. [gtest-message_test.cc](../blob/master/test/gtest-message_test.cc)) on the relevant platforms:
```
cd test

$RUN_TEST -DPLATFORM=osx
$RUN_TEST -DPLATFORM=ios
$RUN_TEST -DPLATFORM=android
$RUN_TEST -DPLATFORM=emscripten
$RUN_TEST -DPLATFORM=mxe
```

Expected output (excerpt):
```
[==========] Running 17 tests from 1 test case.
[----------] Global test environment set-up.
[----------] 17 tests from MessageTest
[ RUN      ] MessageTest.DefaultConstructor
[       OK ] MessageTest.DefaultConstructor (1 ms)
[ RUN      ] MessageTest.CopyConstructor
[       OK ] MessageTest.CopyConstructor (1 ms)
[ RUN      ] MessageTest.ConstructsFromCString
[       OK ] MessageTest.ConstructsFromCString (0 ms)
[ RUN      ] MessageTest.StreamsFloat
[       OK ] MessageTest.StreamsFloat (3 ms)
[ RUN      ] MessageTest.StreamsDouble
[       OK ] MessageTest.StreamsDouble (1 ms)
[ RUN      ] MessageTest.StreamsPointer
[       OK ] MessageTest.StreamsPointer (1 ms)
[ RUN      ] MessageTest.StreamsNullPointer
[       OK ] MessageTest.StreamsNullPointer (0 ms)
[ RUN      ] MessageTest.StreamsCString
[       OK ] MessageTest.StreamsCString (1 ms)
[ RUN      ] MessageTest.StreamsNullCString
[       OK ] MessageTest.StreamsNullCString (0 ms)
[ RUN      ] MessageTest.StreamsString
[       OK ] MessageTest.StreamsString (0 ms)
[ RUN      ] MessageTest.StreamsStringWithEmbeddedNUL
[       OK ] MessageTest.StreamsStringWithEmbeddedNUL (1 ms)
[ RUN      ] MessageTest.StreamsNULChar
[       OK ] MessageTest.StreamsNULChar (0 ms)
[ RUN      ] MessageTest.StreamsInt
[       OK ] MessageTest.StreamsInt (0 ms)
[ RUN      ] MessageTest.StreamsBasicIoManip
[       OK ] MessageTest.StreamsBasicIoManip (1 ms)
[ RUN      ] MessageTest.GetString
[       OK ] MessageTest.GetString (0 ms)
[ RUN      ] MessageTest.StreamsToOStream
[       OK ] MessageTest.StreamsToOStream (0 ms)
[ RUN      ] MessageTest.DoesNotTakeUpMuchStackSpace
[       OK ] MessageTest.DoesNotTakeUpMuchStackSpace (0 ms)
[----------] 17 tests from MessageTest (14 ms total)

[----------] Global test environment tear-down
[==========] 17 tests from 1 test case ran. (22 ms total)
[  PASSED  ] 17 tests.
```

**Notes:**
- A platform-agnostic [CMakeLists.txt](../blob/master/test/CMakeLists.txt) is used, together with this [CTestConfig.cmake](../blob/master/test/CTestConfig.cmake)
- `$RUN_TEST` is a shortcut to `"ctest -S $GTEST_PATH/cmake/run.cmake -VV"`
  - It invokes the [run.cmake](https://github.com/arielm/chronotext-gtest/blob/master/cmake/run.cmake) CTest script.
  - Pass `-V` instead of `-VV` in order to reduce verbosity.