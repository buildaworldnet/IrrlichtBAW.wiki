# API DOCUMENTATION

Read here, https://github.com/buildaworldnet/IrrlichtBAW/wiki/Documentation .

# External Dependencies

1. gl.h header for OpenGL (possible to obtain even on headless servers from mesa-libgl-devel)
2. OpenSSL (libcrypto.a and libssl.a)
3. An OpenCL SDK (can get rid of it by compiling without the two OpenCL files) 
4. **FUTURE** Boost 1.67 (see below for boost dependencies)

**For the non-CMake methods of building (cbp and visual studio):**
1. Have the OpenSSL include files in a directory `../openssl` relative to the repository root
2. **FUTURE** Have the Boost install directory in `../boost` relative to the repository root

# Future Boost Library Dependencies

IrrlichtBAW uses or will use the following Boost libraries:
* Align
* Bimap
* Context (maybe, and if yes only the fcontext_t variant)
* Coroutine (maybe maybe)
* Interprocess
* Special
* Stacktrace (we already have stack tracing on Linux, might be less work to do it on Win)

The maybe's depend on how xplatform and easy to operate the boost::context is, esp w.r.t. Linux, Windows and Android.
The use of coroutine depends on context.
We will not use boost::fibers as we need our own complex scheduler.

# With CMake

MSVC compiler untested, MinGW untested, GCC only tested so far on linux.

To configure (replace build type and path appropriately)
```
cmake -DCMAKE_BUILD_TYPE={Release/Debug} /relative/path/to/source/Irrlicht/
```
To compile Graphics Capable Target
```
make Irrlicht
```
To compile the Headless Server Target
```
make IrrlichtServer
```
If successful the libraries will appear in your build directory.

To install to the relevant predefined directory ( `./lib/Linux`,`./lib/Win32-gcc` etc.)
```
make install
```

You can set your own install path during cmake invocation, you most probably want to explicitly add `lib` to the end.

# Windows 8+ 64bit

Visual Studio solution has targets for a full graphics capable library and a headless server which only supports the NULL device.
MSVC required, minGW build system maintenance will be delegated to the community.
CMake is untested.

# Linux 64bit

The Code::Blocks project (`./source/Irrlicht/Irrlicht-gcc.cbp`) has only targets for a graphic display capable library.
CMake can be used to build both targets.

# (TO COME) Android 7.0 +

# (TO COME LATER) Mac OS

TBD through MoltenVK

# (TO COME EVEN LATER) iOS

TBD through MoltenVK