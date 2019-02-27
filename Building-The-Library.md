# API DOCUMENTATION

Read here, https://github.com/buildaworldnet/IrrlichtBAW/wiki/Documentation .

# Clone

Clone IrrlichtBAW with `git clone --recurse-submodules -j8 https://github.com/buildaworldnet/IrrlichtBAW.git`.
If you haven't cloned `recursive`ly, you can still fix that with
```
git submodule init
git submodule update
```

# External Dependencies

1. gl.h header for OpenGL (possible to obtain even on headless servers from mesa-libgl-devel)
2. OpenSSL (libcrypto.a and libssl.a)
3. An OpenCL SDK (can get rid of it by compiling without the two OpenCL files) 
4. [shaderc](https://github.com/google/shaderc) (as git submodules)
5. **FUTURE** Boost 1.67 (see below for boost dependencies)

**For building without a package manager (codeblocks and CMake with `NASTY_OPENSSL_WORKAROUND`):**
1. Have the OpenSSL include files in a directory `../openssl` relative to the repository root
2. **FUTURE** Have the Boost install directory in `../boost` relative to the repository root
_Or just set up the parts correctly with CMake[-gui] for the dependencies_

# Future Boost Library Dependencies

IrrlichtBAW uses or will use the following Boost libraries:
* Bimap
* Context (maybe, and if yes only the fcontext_t variant)
* Interprocess
* Special
* Stacktrace (we already have stack tracing on Linux, might be less work to do it on Win)

The maybe's depend on how xplatform and easy to operate the boost::context is, esp w.r.t. Linux, Windows and Android.
We will not use boost::fibers as we need our own complex scheduler.

# With CMake

Best to use cmake-gui (combined with `vcpkg` on Windows).

Run cmake-gui and, as usually, give cmake root IrrlichtBAW directory and where you want CMake to put project files. And "Configure". When CMake asks you to choose compiler/IDE, make sure to check whether there's a distinct option for 64bit mode and, if this is the case, choose this one.

Check on all the `SKIP_` options related to testing or installing (those come from shaderc and its dependencies). Also uncheck all the options which triggers testing or installing. If building for MSVC, make sure that options `LLVM_USE_CRT_DEBUG` and `LLVM_USE_CRT_RELEASE` cmake vars are set to to `MTd` and `MT` respectively.
There's also a chance (especially on Windows) that CMake won't be able to find location of openssl automatically and you'll have to set openssl include dir and libs manually.

Important: on Linux, because of bug in shaderc build system, you'll have to put empty file named `libshaderc_combined.a` into `IrrlichtBAW-root-dir/3rdparty/shaderc/libshaderc/`. See [this issue](https://github.com/google/shaderc/issues/568).

For single-config IDEs (Code::Blocks) you'll have to manually set `CMAKE_BUILD_TYPE` to `Debug` or `Release`. `Release` is default.

You also have options `BUILD_EXAMPLES` and `BUILD_TOOLS` which do exactly what they say. By "tools" you should currently understand just `convert2baw`.

For Windows MSVC required, minGW build system maintenance will be delegated to the community.
Clang unmaintained and untested on Linux.

# Linux 64bit

The Code::Blocks project (`./source/Irrlicht/Irrlicht-gcc.cbp`) has only targets for a graphic display capable library.
CMake can be used to build both targets, graphics capable and server headless.

# (TO COME) Android 7.0 +

# (TO COME LATER) Mac OS

TBD through MoltenVK

# (TO COME EVEN LATER) iOS

TBD through MoltenVK