_**Much more information to come here**_

# External Dependencies

1. gl.h header for OpenGL (possible to obtain even on headless servers from mesa-libgl-devel)
2. OpenSSL (libcrypto.a) and include files in a directory `../openssl` relative to the repository root
3. An OpenCL SDK (can get rid of it by compiling without the two OpenCL files) 

# Windows 8+ 64bit

MSVC required, minGW build system maintenance will be delegated to the community.

# Linux 64bit

GCC only through the codeblocks project (`./source/Irrlicht/Irrlicht-gcc.cbp`) for a graphic display capable library.
Makefile only supports the `make serverlib NDEBUG=1 BAW_SERVER=1 NEW__MESHES_DONE=1` target for a server library.

# (TO COME) Android 7.0 +

# (TO COME LATER) Mac OS

TBD through MoltenVK

# (TO COM EVEN LATER) iOS

TBD through MoltenVK