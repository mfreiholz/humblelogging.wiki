# How To Build

Type on your console

```
cd humblelogging
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=install ..
```
  
After you ran these commands you should have a `Makefile` or Visual Studio solution `*.sln` to build the library.
The `install` target will copy all public headers, libraries and cmake scripts into the `CMAKE_INSTALL_PREFIX` directory.


## Build Options

**cmake -DBuildShared=OFF** `default=ON`
> Builds the library as static or shared library.

  
**cmake -DBuildExamples=ON** `default=OFF`
> Builds all sub projects in the `./examples/` folder.


**cmake -DBuildLockFree=ON** `default=OFF`
> Builds the library in lock-free mode. Mutex classes doesn't thread lock execution.


**cmake -DIncludeFunctionSignature=ON** `default=OFF`
> Include current stack's function signature in LogEvent. Does decrease performance.
